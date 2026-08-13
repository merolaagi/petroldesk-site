# petroldesk.com

Landing page for PetrolDesk. Static HTML, no build step, no dependencies.

Deployed on Cloudflare Pages from this repository — push to `main` and it is live
in about thirty seconds. It stays up whether or not the outlet machine is running,
which is the reason it is not served through the tunnel.

- `petroldesk.com` → this page (Cloudflare Pages)
- `demo.petroldesk.com` → the application (Cloudflare Tunnel to the Mac Mini)

Edit `index.html` and push. That is the whole workflow.
