# n8n-learning

A local n8n instance for following tutorials. It runs in Docker from `docker-compose.yml`, and workflows and credentials are stored in the `n8n_data` Docker volume, so they survive restarts.

## Opening the editor

In a Codespace, n8n is at `https://<codespace-name>-5678.app.github.dev`. You can also open the **Ports** tab in VS Code and click the globe icon next to port **5678**. If VS Code forwards the port to your computer, http://localhost:5678 works too.

The first time you open it, n8n asks you to create an owner account. That account only exists on this machine.

## Commands

Run these from this folder.

| What | Command |
| --- | --- |
| Start | `docker compose up -d` |
| Stop | `docker compose down` |
| See the logs | `docker logs -f n8n` |
| Update n8n | `docker compose pull && docker compose up -d` |
| Check the version | `docker exec n8n n8n --version` |
| Check it's healthy | `curl localhost:5678/healthz` |

If the Codespace stops, run `docker compose up -d` again after it starts back up.

## Troubleshooting

**"Connection lost" in the editor, or workflows won't run.** Run `docker logs n8n`. If it shows `Origin header does NOT match the expected origin`, the editor's live connection is being rejected. This happens when you open n8n at `localhost:5678` through Codespaces port forwarding while it uses WebSockets. `N8N_PUSH_BACKEND=sse` in `docker-compose.yml` prevents it, so keep that line. If you ever remove it, open n8n only at the `app.github.dev` address.

**"Last session crashed" in the logs.** This is harmless. It means the Codespace stopped while n8n was running. n8n recovers on its own.

**The page won't load right after the Codespace starts.** n8n takes about a minute to start. Wait for `Editor is now accessible` in `docker logs n8n`, then refresh. If `docker ps` doesn't list `n8n`, run `docker compose up -d`.

After changing `docker-compose.yml`, run `docker compose up -d` to apply it.

## Webhooks

Webhook URLs point to the Codespace's public address. Port 5678 is private by default, so only you can open it while signed in to GitHub. If an outside service (like Stripe or Slack) needs to call your webhooks, make the port public: right-click it in the Ports tab, then choose **Port Visibility → Public**.

## Resetting

To delete all workflows, credentials and settings and start fresh:

```bash
docker compose down -v
docker compose up -d
```
