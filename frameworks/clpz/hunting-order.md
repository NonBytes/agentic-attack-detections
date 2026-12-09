# CLPZ hunting order

Run these in order. Each says what data it needs and what a hit means. Everything is built from one intrusion's telemetry: baseline on your own data before alerting.

1. **User agents** — [01-clpz-user-agents.kql](sentinel/hunting/01-clpz-user-agents.kql) (or the Sigma rule in [`sigma/web/`](sigma/web) on your SIEM). Needs web server or proxy logs. A `CLPZ-` or `clpz-` user agent is the kit's own naming: no legitimate traffic looks like this. If it hits, the kit is or was working the service — pull everything the same source addresses did.

2. **URI and route markers** — [02-clpz-uri-and-route-markers.kql](sentinel/hunting/02-clpz-uri-and-route-markers.kql). Needs web server or proxy logs with query strings. `clpzhost=` and `/clpz-` paths mean the kit's automation is driving requests, either calibrating a route or using one it planted. A hit on `/clpz-` paths you cannot explain means someone planted routes on your gateway: go to step 3 immediately.

3. **Gateway config imports** — [03-clpz-gateway-config-imports.kql](sentinel/hunting/03-clpz-gateway-config-imports.kql). Needs the gateway's admin access logs (or a proxy in front of the admin API). Any external POST to `/admin/config` is wrong; a 201 means the config was accepted and routes may have been planted. Then dump the running config and grep for the route names in [source-code-signals.md](source-code-signals.md) (`clpz-*`), and diff against the last known-good config.

4. **Host review on the database tier** — for hosts the gateway routes point at: role `clpz_svc` in the database, `/tmp/clpz_tar`, `clpz_<hex>.out` files, `.clpzbkp` backups, `su` bursts in auth logs. These are indicators of the kit's collection and execution stage.

5. **Inclusion calibration in application logs** — grep application and web logs for `__clpz_missing_` and `__clpz_negative_`. Hits mean the kit (or a rename of it) calibrated a file-inclusion flaw on that application, even if nothing else matched.

What a clean run looks like: no `CLPZ-`/`clpz-` user agents, no `clpzhost=`, no `/clpz-` paths, no external POSTs to the gateway admin API. Anything else is context, not the kit: the `medicao` user agent and `python-requests` alone are too common to act on.
