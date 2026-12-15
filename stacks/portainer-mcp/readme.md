# portainer-mcp
Official image `portainer/portainer-mcp`, run in HTTP mode so agents can list stacks, read status/logs and (when enabled) redeploy git stacks.
Upstream marks this project deprecated / unsupported / not for production, treat it as a homelab convenience.

## Setup
1. In Portainer create a dedicated **non-admin** user (e.g. `mcp-deployer`) with access to the one environment, then My account > Access tokens > create a token (`ptr_...`). Never use an admin token. Portainer RBAC is per environment, not per stack.
2. Deploy this stack with the env from `example.env`. Generate the gate token with `openssl rand -hex 32`.
3. Pick the image tag that matches your Portainer minor.
4. Connect a client:
   ```sh
   claude mcp add portainer --transport http http://<host>:8211/mcp \
     --header "Authorization: Bearer <PORTAINER_MCP_AUTH_TOKEN>" \
     --header "X-Portainer-API-Key: <ptr_user_key>"
   ```

## Notes
- Starts read-only (`PORTAINER_READ_ONLY=1`). Writing is a deliberate switch; remember a redeploy with partial env replaces all stack env.
- This compose uses plaintext HTTP, valid only on the trusted LAN/VPN. The gate token and every Portainer key are sent unencrypted. For TLS put it behind nginx-proxy: drop the published port, set `PORTAINER_MCP_TRUST_PROXY_TLS=1` and `PORTAINER_MCP_FORWARDED_ALLOW_IPS=<nginx subnet>`, join nginx's docker network, forward `Host` and `X-Forwarded-Proto: https`.
- Do not set `PORTAINER_API_KEY` here, HTTP mode takes the key per client and refuses to boot if it is set.
- Env values are redacted by default (`PORTAINER_EXPOSE_ENV_VALUES` stays off).
- Deploy order still matters for the media stacks (media-init first); this MCP does not know about it.
