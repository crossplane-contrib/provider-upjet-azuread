<!--
SPDX-FileCopyrightText: 2026 The Crossplane Authors <https://crossplane.io>

SPDX-License-Identifier: CC-BY-4.0
-->

# Authentication

`provider-azuread` authenticates to Microsoft Entra ID with the credentials
that a `ProviderConfig` selects in `spec.credentials.source`. This page
describes the `OIDCTokenRequest` source. The
[configuration guide](docs/monolith/Configuration.md) describes the `Secret`
source.

## Authentication using a ServiceAccount token

With the `OIDCTokenRequest` source, `provider-azuread` requests a short-lived
token for a Kubernetes `ServiceAccount` via the TokenRequest API and exchanges
it for an access token of the identity in `spec.clientID`, using a federated
identity credential [[1]]. Each `ProviderConfig` references its own
`ServiceAccount`, so every team or namespace can have its own identity while
one provider pod reconciles the resources of all of them. It works on any
cluster whose OIDC issuer Microsoft Entra ID can reach.

The identity is a user-assigned managed identity or an app registration. It
needs a federated identity credential with the cluster's OIDC issuer URL, the
subject `system:serviceaccount:<namespace>:<name>` and the audience
`api://AzureADTokenExchange`. An identity can have at most 20 federated identity
credentials [[2]]. It also needs the Microsoft Graph application permissions
for the resources it manages: an Azure role assignment grants none of them.
The `ServiceAccount` needs no annotations, and the Azure workload identity
webhook isn't involved.

An example for the namespace-scoped `ProviderConfig` is as follows:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: entra-identity
  namespace: team-a
---
apiVersion: azuread.m.upbound.io/v1beta1
kind: ProviderConfig
metadata:
  name: default
  namespace: team-a
spec:
  credentials:
    source: OIDCTokenRequest
    oidcTokenRequest:
      tokenConfig:
        source: ServiceAccount
        serviceAccountRef:
          name: entra-identity
  clientID: <clientId of the identity with the federated identity credential>
  tenantID: <tenant ID>
```

`serviceAccountRef.audience` is optional and defaults to
`api://AzureADTokenExchange`. It must match the audience of the federated
identity credential.

For the namespace-scoped `ProviderConfig`, the `ServiceAccount` is always the
one in the `ProviderConfig`'s own namespace, and validation rejects a
`serviceAccountRef.namespace`. A `ProviderConfig` in one namespace therefore
can't use an identity that is federated with another namespace's
`ServiceAccount`. For the cluster-scoped `ClusterProviderConfig` and the legacy
cluster-scoped `ProviderConfig`, `serviceAccountRef.namespace` is required and
may name any namespace. Anyone who can create one of the cluster-scoped kinds
can use every `ServiceAccount` that the provider may request tokens for, and
with it every identity federated with one of them. Grant that permission as
carefully as access to the identities themselves, and use the namespace-scoped
`ProviderConfig` for tenants.

The provider's own `ServiceAccount` needs the `create` verb on
`serviceaccounts/token`, which Crossplane doesn't grant.
`examples/deploymentruntimeconfig-oidc-token-request.yaml` grants it for the
`ServiceAccount` name `entra-identity` in one tenant namespace. Keep the
`resourceNames` of that role: without them the provider could request a token
for any `ServiceAccount` in the namespaces it's bound in, and act as it.
`examples/validatingadmissionpolicy-oidc-token-request.yaml` is an optional
policy that allows no other credential source in a namespace-scoped
`ProviderConfig`.

The provider requests tokens that are valid for one hour and reuses each one
for the first half of its lifetime. After the `ServiceAccount` is deleted, or
the provider's permission to request tokens for it is revoked, no
reconciliation that starts more than half an hour later authenticates as the
identity. Access tokens that Microsoft Entra ID has already issued remain valid
until they expire. To cut access off sooner, delete the identity's federated
identity credential.

[1]: https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust

[2]: https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-considerations
