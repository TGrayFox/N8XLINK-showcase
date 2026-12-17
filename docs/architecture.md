# System architecture

The web application and extension are separate client contexts. Next.js routes provide application endpoints; local browser state and Supabase cover different persistence paths. The diagram describes reviewed components, not a guarantee of accepted synchronization, payments or extension authentication.

```mermaid
flowchart LR
  WEB["Web interface"] --> API["Next.js routes"]
  EXT["Manifest V3 extension"] --> API
  WEB --> LOCAL["Local browser state"]
  API --> CLOUD["Supabase integration"]
  CLOUD --> DATA["Saved links and related data"]
```

Solid arrows show conceptual application relationships. Dashed arrows identify optional or not independently accepted integrations. Arrows are not network-security guarantees.

## Boundaries

Cloud, payment and browser extension flows have not received complete end-to-end acceptance in this review. A separately tested dependency candidate is not the same as an integrated main-branch fix. The screenshot’s “System Online” label is interface copy, not a connectivity result.

Dependency follow-up and integration acceptance remain open. No payment, Supabase or browser credentials are included.

The full application source and configuration remain private. This documentation contains no endpoints, credentials or deployment bindings.
