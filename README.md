# macmini

Expose Docker Desktop app (port 80) on Mac mini to the internet using Cloudflare Tunnel.

## Overview

This repo documents the setup for making the Docker app running on this Mac mini accessible via a public URL using Cloudflare Tunnel (free).

**App URL:** https://macmini.chanoninnet.com

## Setup: Cloudflare Tunnel

### 1. Install cloudflared on Mac mini

```bash
brew install cloudflared
```

### 2. Login to Cloudflare

```bash
cloudflared tunnel login
```

### 3. Create a tunnel

```bash
cloudflared tunnel create macmini
```

### 4. Configure the tunnel

Create `~/.cloudflared/config.yml`:

```yaml
tunnel: macmini
credentials-file: ~/.cloudflared/<TUNNEL_ID>.json

ingress:
  - hostname: macmini.chanoninnet.com
      service: http://localhost:80
        - service: http_status:404
        ```

        ### 5. Route DNS

        ```bash
        cloudflared tunnel route dns macmini macmini.chanoninnet.com
        ```

        ### 6. Run the tunnel

        ```bash
        cloudflared tunnel run macmini
        ```

        ### 7. Run as a service (auto-start)

        ```bash
        sudo cloudflared service install
        ```

        ## Requirements

        - Mac mini with Docker Desktop running
        - Cloudflare account with chanoninnet.com domain
        - Homebrew installed
