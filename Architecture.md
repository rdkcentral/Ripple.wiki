# Architecture

Ripple sits between Firebolt apps and platform providers, translating API calls and enforcing capabilities and grants. It serves as a middleware layer that manages communication, security, and functionality routing between applications and various backend services.

## High-Level Architecture

### System Overview

```mermaid
graph TB
    subgraph Applications
        FA[Firebolt Apps]
    end

    subgraph "Ripple Core"
        direction TB
        
        subgraph "Gateway Layer"
            GW[Gateway Server]
            CM[Configuration Manager]
            ASM[AppSessionManager]
            ALM[AppLifecycleManager]
            AE[AppEvents]
        end
        
        subgraph "Processing Layer"
            RR[RpcRouter]
            OV[OpenRPCValidator]
            RE[RuleEngine]
        end
        
        subgraph "Security Layer"
            PA[Permission Authorization]
            UG[UserGrants]
        end
        
        subgraph "Protocol Broker Layer"
            EB[Endpoint Broker]
            subgraph "Protocol Handlers"
                TB[Thunder Broker]
                WB[WebSocket Broker]
                HB[HTTP Broker]
            end
        end
        
        subgraph "Service Broker Layer"
            SC[Service Controller]
        end
    end

    subgraph "Backend Services"
        TS[Thunder Services]
        WS[WebSocket Services]
        HS[HTTP Services]
    end

    %% Gateway Layer Connections
    FA <-->|JSON-RPC/WS| GW
    GW --> ASM
    ASM --> ALM
    ALM --> AE
    
    %% Processing Layer Connections
    GW --> RR
    RR --> OV
    
    %% Security Layer Connections
    RR --> PA
    PA --> UG
    
    %% Service Flow
    RR --> RE
    RE --> SC
    
    %% Protocol Broker Flow
    RE --> EB
    EB --> TB
    EB --> WB
    EB --> HB
    
    %% Backend Connections
    TB <--> TS
    WB <--> WS
    HB <--> HS
    
    %% Configuration Connections
    RR --> CM
    CM --> SC

    classDef core fill:#e1f5fe,stroke:#01579b
    classDef broker fill:#fff3e0,stroke:#ff6f00
    classDef backend fill:#f1f8e9,stroke:#33691e
    classDef apps fill:#fce4ec,stroke:#880e4f
    classDef security fill:#ffebee,stroke:#c62828
    classDef gateway fill:#e8f5e9,stroke:#2e7d32
    classDef processing fill:#fff3e0,stroke:#f57f17
    
    class GW,ASM,ALM,AE gateway
    class RR,OV,RE processing
    class PA,UG security
    class TB,WB,HB,EB broker
    class SC,CM core
    class TS,WS,HS backend
    class FA apps
```

Key Components:
- **Gateway Layer**:
  - **Gateway Server**: Manages WebSocket connections and JSON-RPC communication
  - **AppSessionManager**: Handles app session state and management
  - **AppLifecycleManager**: Controls application lifecycle states
  - **AppEvents**: Manages application event handling and distribution

- **Processing Layer**:
  - **RpcRouter**: Routes and validates JSON-RPC requests
  - **OpenRPCValidator**: Validates requests against OpenRPC specifications
  - **RuleEngine**: Processes and applies routing and transformation rules

- **Security Layer**:
  - **Permission Authorization**: Manages API access permissions
  - **UserGrants**: Handles user-specific permissions and grants

- **Broker Layer**:
  - **Endpoint Broker**: Central routing for all protocol-specific brokers
  - **Thunder/WebSocket/HTTP Brokers**: Protocol-specific handlers

- **Core Services**:
  - **Service Controller**: Manages service lifecycle and communication
  - **Configuration Manager**: Manages system configuration and manifests

### Boot Process
1. **Initialization**: Gateway Main starts and loads configuration
2. **Service Loading**: Core services are initialized
3. **Extension Loading**: Device and operator extensions are loaded
4. **Manifest Processing**: Configuration manifests are parsed and applied
5. **Broker Initialization**: Communication brokers are established
6. **Gateway Server Start**: WebSocket server begins accepting connections

### Firebolt Gateway WebSocket Server
- Manages WebSocket connections from Firebolt applications
- Handles connection lifecycle (connect, authenticate, disconnect)
- Maintains session state for each connected application
- Processes incoming JSON-RPC requests
- Routes responses and events back to applications

### Connection Management
- **Application Connections**: 
  - Authentication and authorization
  - Session tracking
  - Connection pooling
  - Event subscription management
- **Service Connections**:
  - Connection establishment with backends
  - Connection health monitoring
  - Automatic reconnection
  - Load balancing

### Function Routing
1. Request arrives at Gateway
2. Request is validated and authenticated
3. Function name is matched against routing rules
4. Request is forwarded to appropriate handler
5. Handler processes request through relevant broker
6. Response is transformed and returned

## Broker Architecture and Request Routing

Ripple uses a sophisticated broker system to route requests from Firebolt applications to appropriate backend providers based on configured rules.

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

### Broker Types
1. **Thunder Broker**:
   - Manages WebSocket connections to Thunder plugins
   - Handles request/response cycles
   - Manages event subscriptions
   - Provides connection pooling

2. **WebSocket Broker**:
   - Handles persistent WebSocket connections
   - Manages real-time event streaming
   - Provides bi-directional communication

3. **HTTP Broker**:
   - Manages REST API communications
   - Handles request/response transformations
   - Supports various authentication methods

### Request Flow
1. Firebolt app sends request to Gateway
2. Gateway matches request against rules
3. Request is routed to appropriate broker
4. Broker transforms request if needed
5. Request is sent to provider
6. Response is transformed and returned

### Rule-Based Routing
- Rules defined in configuration files
- Method patterns determine routing
- Support for request/response transformations
- Event subscription management
- Error handling and fallbacks

## Runtime Components
- **Gateway Main**: 
  - Core process that starts services
  - Loads and manages extensions
  - Coordinates system components
  

- **Extensions**: 
  - Implement device/operator logic through contracts
  - Provide modular functionality
  - Enable platform customization
  - _Note: Extensions will be deprecated in future versions and replaced with Extension as Service._

- **IEC (Inter-Extension Communication)**: 
  - Enables typed requests/events between extensions
  - Manages extension dependencies
  - Coordinates extension interactions
  - _Note: IEC will be deprecated in future versions and replaced with Service Messages._
  
- **Manifests**: 
  - Define bootstrap configurations
  - Specify device capabilities
  - List available applications
  - Configure extension parameters

## Service Architecture

### Service Controller
- Manages service lifecycle
- Handles service registration/deregistration
- Monitors service health
- Manages service configuration
- Coordinates service updates

### Service Registry
- Maintains catalog of available services
- Tracks service endpoints and capabilities
- Manages service dependencies
- Provides service discovery
- Updates service status

### Service API Routing
- Routes requests to appropriate services
- Handles service versioning
- Manages API transformations
- Implements fallback logic
- Provides error handling

## Service Interaction
![Service Interactions](images/Service-interactions.png)

## Service Extensibility

Ripple supports dynamic service integration through its BYOS (Bring Your Own Service) architecture, allowing operators to extend the platform with their own services and functionality. This enables custom implementations while maintaining standardization and security.

Learn more about **BYOS** : [[Bring Your Own Service|BYOS]]

See also: [[Manifests]], [[Brokers and Rules System]].
