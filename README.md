# SKYSERVER

Landing page for the SKYSERVER homelab at https://skydriven.xyz.

## Nuxt development

The public service directory runs on Nuxt 4 with Nuxt UI and Tailwind CSS.
Docker Compose builds a prerendered version and serves it through Nginx.

Use Node.js `^22.22.3`, `^24.15.0`, or `>=26.0.0` (Node 24 LTS recommended).

```sh
npm ci
npm run dev
```

Open http://127.0.0.1:3000. Run `npm run build` to create a production build,
then `npm run preview` to preview it locally.
Run `npm run generate` to produce the static site in `.output/public`, as used
by the Docker image. This deployment supports prerendered public pages; future
server-side APIs will require a Node runtime deployment.

### VS Code

Install the workspace's recommended extensions when prompted: Vue (Official),
Prettier, and EditorConfig. Disable Vetur in this workspace if already installed.
Vue (Official) provides Vue and TypeScript language support; Prettier formats
Vue, JavaScript, TypeScript, and JSON files on save using `.prettierrc.json`.
EditorConfig standardizes indentation and line endings across editors.

Use **Terminal > Run Task** for the Nuxt dev, build, and preview commands.
These commands require the compatible Node version described above.

## Public landing page

A Nuxt service directory prerendered for Nginx. The page has no application-level
login or session handling. Each linked service enforces its own access policy.

- `app/pages/index.vue`: landing page and service links using Nuxt UI cards.
- `app/assets/css/main.css` and `app/app.config.ts`: styles and UI theme.
- `Dockerfile`: Node 24 build stage and digest-pinned Nginx runtime.
- `compose.yml`: Docker Compose deployment, retaining project name
  `landing`, container name `homelab-landing`, and external network `npm_default`.

## Deploy on the existing homelab

The external Docker network `npm_default` must already exist. The existing
Traefik proxy joins that network and routes to `homelab-landing:80`.
No host port is published by this application.

```sh
docker compose -f compose.yml config -q
docker compose -f compose.yml up -d --build
```

After a checkout or pull, rebuild the image and recreate the service:

```sh
docker compose -f compose.yml up -d --build landing
```

The homelab checkout uses `projects/skyserver` directly.
From the homelab root, deploy with:

```sh
docker compose -f projects/skyserver/compose.yml up -d --build
```

The independent repository must be cloned separately when restoring the homelab.

## Private management links

The landing page includes direct links to Proxmox at
`https://192.168.1.41:8006/` and Pi-hole at `http://192.168.1.65/admin/`.
Away from home, connect the browsing device to Tailscale first. On the home
network, the same addresses can be reached locally. No SSH tunnel is needed
when the Tailscale subnet route works.

These cards are public links, not access controls. Access depends on private
network reachability, Tailscale policy, and each service's own authentication.
They do not add a public proxy route or require a Skyserver backend.
Proxmox may show a certificate warning for its LAN IP; the card does not resolve
certificate trust.

Verification on 2026-12-30: the development client's Tailscale network map lists
vpn01 as the primary router for `192.168.1.0/24`, Windows selects Tailscale for
both destinations, Proxmox returns HTTP 200 with certificate verification
bypassed for the connectivity check, and Pi-hole redirects to its login page.
The client was on home Wi-Fi, so access from outside home remains unverified.
Before declaring remote access ready, use a phone on mobile data with Wi-Fi
disabled and Tailscale connected, and confirm both login pages load. If either
fails, have the server agent inspect route approval, client route acceptance,
tailnet permissions, vpn01 IP forwarding, and relevant firewalls, then propose
the smallest necessary change for approval.

## Future admin dashboard

The approved [Cloudflare Access setup](docs/cloudflare-access.md) covers the
landing page, Uptime Kuma, Beszel, and Coolify, while Nextcloud retains its native
login. Live Access configuration and verification are pending; repository changes
alone do not enable this protection.

The admin dashboard is future work. Preserve the landing page for authorized
users and enforce authentication and authorization on server-side admin routes
and data operations when the dashboard is implemented.
