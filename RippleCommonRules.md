# Ripple Common Rules Configuration

The `ripple.common.rules.json` file is a central configuration file that defines how Ripple routes and transforms requests between Firebolt applications and various backend services.

## File Structure

```json
{
  "imports": [],
  "endpoints": {},
  "rules": {}
}
```

## Components

### Imports
- References to other rule files
- Allows modular rule organization
- Supports rule reuse across configurations

### Endpoints
Defines available service endpoints:

#### Thunder Endpoint
```json
"thunder": {
  "protocol": "thunder",
  "url": "ws://127.0.0.1:9998/jsonrpc"
}
```

#### WebSocket Endpoint
```json
"XYZ_Socket": {
  "protocol": "websocket",
  "url": "ws://127.0.0.1:9005/xyz",
  "jsonrpc": false
}
```

#### HTTP Endpoint
```json
"XYZ_Http": {
  "protocol": "http",
  "url": "http://127.0.0.1:9005/xyz",
  "jsonrpc": true
}
```

### Rules
Defines method routing and transformation rules.

#### Rule Structure
```json
"method.name": {
  "endpoint": "endpoint_name",
  "alias": "backend_method",
  "transform": {
    "request": "jq_transform",
    "response": "jq_transform",
    "event": "jq_transform"
  }
}
```

## Rule Types

### Direct Mapping Rules
Maps Firebolt methods directly to backend methods:
```json
"device.id": {
  "endpoint": "service",
  "alias": "ripple:channel:service_provider_xyz:device_service"
}
```

### Transform Rules
Includes request/response transformations:
```json
"device.name": {
  "alias": "org.rdk.System.getFriendlyName",
  "transform": {
    "response": "$function.return_or_else(.result.friendlyName, \"Living Room\")"
  }
}
```

### Workflow Rules
Aggregates multiple method calls:
```json
"accessibility.closedCaptionsSettings": {
  "alias": "workflow",
  "endpoint": "workflow",
  "sources": [
    {
      "method": "closedcaptions.enabled",
      "namespace": "enabled"
    },
    {
      "method": "closedcaptions.fontSize",
      "namespace": "fontSize"
    }
  ]
}
```

### Event Rules
Handles event subscriptions and transformations:
```json
"device.onNetworkChanged": {
  "alias": "org.rdk.Network.onConnectionstatusChanged",
  "transform": {
    "event": "(.value | fromjson | .value)"
  }
}
```

### Set, Get and Event Example
```json
    "localization.preferredAudioLanguages": {
      "alias": "org.rdk.UserSettings.getPreferredAudioLanguages",
      "transform": {
        "response": "$function.return_or_else(.result | split(\",\"), [])"
      }
    },
    "localization.setPreferredAudioLanguages": {
      "alias": "org.rdk.UserSettings.setPreferredAudioLanguages",
      "transform": {
        "request": "{ preferredLanguages: (.value | join(\",\"))}",
        "response": "$function.return_or_error(null, \"couldn't set preferred audio languages\")"
      }
    },
    "localization.onPreferredAudioLanguagesChanged": {
      "alias": "org.rdk.UserSettings.onPreferredAudioLanguagesChanged",
      "transform": {
        "event": "(.preferredLanguages | split(\",\"))",
        "rpcv2_event": "{ \"preferredAudioLanguages\": $event }"
      }
    },
```
## Transformations

### Request Transformations
- Modify request before sending to backend
- Format conversion
- Parameter mapping
- Context injection

### Response Transformations
- Modify backend response
- Error handling
- Data formatting
- Default value handling

### Event Transformations
- Transform event data
- Filter events
- Format event payload
- Add context information

## Function Utilities

### Built-in Functions
- `return_or_else`: Returns value or default
- `return_or_error`: Returns value or error
- `territory_thunder2firebolt`: Maps territory codes
- And more...

## Best Practices

1. Organization
   - Group related rules together
   - Use meaningful rule names
   - Document complex transformations

2. Transformations
   - Keep transforms simple and readable
   - Handle error cases
   - Provide default values
   - Validate data formats

3. Performance
   - Use efficient JQ transforms
   - Minimize workflow sources
   - Cache when appropriate
   - Handle timeouts

4. Maintenance
   - Regular validation of rules
   - Version control
   - Documentation updates
   - Testing of transformations

5. Security
   - Validate inputs
   - Sanitize outputs
   - Handle sensitive data

## See also

- [Endpoint Broker](./EndpointBroker)
- [Thunder Broker](./ThunderBroker)
