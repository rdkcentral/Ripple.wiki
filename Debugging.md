# Debugging

## VS Code (LLDB)
1. Install CodeLLDB extension.
2. Open `core/main/main.rs`.
3. Set breakpoints and click **Debug** on the main entry.
4. Inspect variables and step through extension loading and broker calls.

## Common tips
- Start Ripple from VS Code so relative paths to manifests are consistent.
- Log at `debug` when working on jq rules or broker wiring.
