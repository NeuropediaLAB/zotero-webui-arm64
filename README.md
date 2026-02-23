# Zotero WebUI - ARM64 Build (NeuroPediaLab Fork)

This is a fork of [on-prem-zotero-webui](https://github.com/joonsoome/on-prem-zotero-webui) with ARM64 support and SASS bug fixes.

## Changes from Upstream

### Bug Fixes
- **Fixed SASS compilation error** in `web-common/scss/abstracts/functions/_breakpoints.scss`
  - Replaced deprecated `if(sass(...))` syntax with modern SASS `if()` function
  - This allows the project to compile on ARM64 architecture (Raspberry Pi)

### ARM64 Support
- Built and tested on Raspberry Pi 5 (aarch64)
- Docker images available in local registry: `192.168.0.105:5555`

## Deployment

### Docker Images
```bash
192.168.0.105:5555/zotero-pdf-proxy:latest
192.168.0.105:5555/zotero-web-library:latest
```

### Docker Swarm
```bash
docker stack deploy -c zotero-stack.yml zotero
```

See `zotero-stack.yml` for configuration example.

## Configuration

Environment variables for `web-library`:
- `ZOTERO_API_KEY`: Your Zotero API key
- `ZOTERO_USER_ID`: Your Zotero user ID
- `ZOTERO_USER_SLUG`: Your Zotero username
- `PDF_PROXY_BASE_URL`: URL to PDF proxy service
- `WEB_LIBRARY_BASIC_AUTH_USER`: Basic auth username
- `WEB_LIBRARY_BASIC_AUTH_PASSWORD`: Basic auth password

Environment variables for `pdf-proxy`:
- `ZOTERO_ROOT`: Path to Zotero storage directory
- `PDF_PROXY_BASIC_AUTH_USER`: Basic auth username
- `PDF_PROXY_BASIC_AUTH_PASSWORD`: Basic auth password

## Build

To build ARM64 images:
```bash
docker build -t zotero-pdf-proxy:arm64 -f Dockerfile.pdf-proxy .
docker build -t zotero-web-library:arm64 -f Dockerfile.web-library.fixed3 .
```

Note: Use `Dockerfile.web-library.fixed3` which includes the SASS fix.

## Original Project

- Repository: https://github.com/joonsoome/on-prem-zotero-webui
- License: AGPLv3

## License

This fork maintains the original AGPLv3 license.

---

**NeuroPediaLab** - 2026
