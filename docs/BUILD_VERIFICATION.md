# Build & Functional Verification Report

- **Verification Date:** `2026-12-16`
- **Verified By:** **Jeffs' Automated build and deploy agent** (running via Pi Agent in GitHub Actions)
- **Repository:** `jsoehner/chess-demo` (`main`)
- **Status:** `VERIFIED`
- **Detected Stack:** Rust (`rustc`) + WebAssembly (`wasm-pack`, `wasm32-unknown-unknown`) + Static HTML/JS Web UI (`index.html`)

---

## 1. Trusted OSS Configuration

Repository is configured to use `https://jsigroup-oss.duckdns.org` in CI for resolving dependencies when mTLS is provided.

---

## 2. Build Commands

```bash
# Compile Rust chess engine to WebAssembly and bundle package
./package.sh

# Serve static viewer + WASM bundle on an isolated port
unzip grandmaster-chess-ai-20261216.zip
cd grandmaster-chess-ai-20261216
nohup python3 -m http.server 8080 > server.log 2>&1 &
```

### Build & Package Outcomes

| Check | Command | Outcome |
| :--- | :--- | :--- |
| WASM Release Build & Packaging | `./package.sh` | **PASS** — Successfully built WASM assets and bundled into `grandmaster-chess-ai-20261216.zip` |

---

## 3. Functional Verification

### Guided Headless Chrome Verification

Executed against `http://localhost:8080/` using `browser_verify.py`:

- **Page Title:** `Grandmaster Chess AI · Pro`
- **HTTP Status:** `200`
- **Console Errors:** `[]` (0 errors)
- **Uncaught JS Exceptions:** `[]` (0 exceptions)

The functional UI verification passed cleanly and screenshots were captured. Evaluated endpoints returned expected valid payloads.
