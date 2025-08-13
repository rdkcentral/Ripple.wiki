# Developer Setup

## Recommended tooling
- VS Code (or Neovim)
- Rust Analyzer extension
- `clippy` and `rustfmt`
- `pre-commit` hooks

### Enable clippy diagnostics in VS Code
Add to your user settings:
```json
{
  "rust-analyzer.check.command": "clippy"
}
```

### Pre‑commit
```bash
brew install pre-commit   # or: pip install pre-commit
pre-commit install
```

### Coverage locally
Use the helper script before pushing:
```bash
./coverage.sh
```
