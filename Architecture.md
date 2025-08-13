# Architecture

Ripple sits between Firebolt apps and platform providers, translating API calls and enforcing capabilities and grants.

```mermaid
graph LR
    A1[Firebolt App 1]
    A2[Firebolt App 2]
    G[Ripple Gateway]
    B1[Thunder]
    B2[WebSocket]
    B3[HTTP]
    P1[Thunder Plugins]
    P2[Internal WS Services]
    P3[Backend HTTP APIs]
    
    subgraph Apps
        A1
        A2
    end
    
    subgraph Brokers
        B1
        B2
        B3
    end
    
    subgraph Providers
        P1
        P2
        P3
    end
    
    A1-->|JSON-RPC/WS|G
    A2-->|JSON-RPC/WS|G
    G---B1
    G---B2
    G---B3
    B1---P1
    B2---P2
    B3---P3
```
## Service Interaction
![Service Interactions](images/Service-interactions.png)

## Runtime pieces
- **Gateway Main**: starts services, loads extensions
- **Extensions**: device/operator logic implementing **contracts**
- **IEC**: inter‑extension comms via typed requests/events
- **Manifests**: bootstrap configs (device, app library, extension list)

See also: [[SDK & Contracts]], [[Manifests]], [[Brokers & Rules (jq)]].
