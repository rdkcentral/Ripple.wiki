# Brokers & Rules (jq)

## Brokers
Ripple uses **brokers** to talk to providers:
- **Thunder** (default)
- **WebSocket**
- **HTTP**

Authentication can be enforced per endpoint (e.g., bearer tokens injected via headers or query).

## Rules Engine (jq)
Many Thunder↔︎Firebolt translations are simple JSON shape changes. Use **jq** filters to transform requests, responses, and events near the broker boundary.

### Example Use Cases
- **Time zone mapping**: map a Firebolt method to a Thunder API and extract the `.timezone` field from the response
- **Secure storage get/set**: remap fields to include `namespace` (e.g., `$context.appId`) and coerce success responses to `null` or to a structured error

> **Note**: Store jq rules in a config section associated with a brokered endpoint, and reference by API name. Keep them versioned alongside manifests.

## JQ Rules Function Support

### Rule Function Definition
Rule functions are defined using this JSON structure:

```json
{
    "functions": {
        "territory_firebolt2thunder": {
            "params": ["territory", "default"],
            "body": "if $territory == \"US\" then { \"territory\": \"USA\" } else { \"territory\": $default } end"
        }
    }
}
```

### Function Parameters
- Parameters are referenced using `$` prefix (e.g., `$territory`)
- Similar to contextual variables like `$context.app_id`
- Can accept zero or more parameters

### Importing Functions
Add function definitions to your rules file:

```json
{
    "imports": [
        "/etc/ripple/rules/rule_utils.json"
    ]
}
```

### Example Rule Implementation
```json
{
    "localization.setCountryCode": {
        "alias": "org.rdk.System.setTerritory",
        "transform": {
            "request": "$function.territory_firebolt2thunder(.value, \"USA\")",
            "response": "$function.return_or_error(null, \"couldn't set countrycode\")"
        }
    }
}
```

> **Best Practice**: Use functions to centralize common JQ rule patterns and improve maintainability.