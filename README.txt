# corporatehumor.lol (Vercel-ready)

## Deploy
1) Go to vercel.com → New Project → Other → drag this folder in.
2) After deploy, go to Project → Settings → Domains → add `corporatehumor.lol`.
3) In Porkbun DNS add:
   - A @ → 76.76.21.21
   - CNAME www → cname.vercel-dns.com
4) Wait a few minutes, then enable HTTPS. `vercel.json` forces https + apex domain.

## Edit
- Replace `assets/logo.png` with your real logo.
- Update the email form action with your Formspree endpoint.
- Tagline is in index.html (.tagline). Logo max width set to 250px in CSS.
