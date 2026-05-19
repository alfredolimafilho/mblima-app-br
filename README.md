# MBLima Holding — site institucional

Site estático. Deploy no Railway:

1. Suba esta pasta para um repositório no GitHub.
2. Railway > New Project > Deploy from GitHub repo.
3. O Railway detecta o package.json, roda `npm install` e `npm start`.
4. Settings > Networking > Custom Domain: mblima.app.br (e www.mblima.app.br).
5. Configure o DNS no Cloudflare (CNAME da raiz -> destino do Railway).

NÃO troque $PORT por número fixo: o Railway injeta a porta automaticamente.
