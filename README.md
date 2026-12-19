# easyplanning-relay — relai durable de la démo easy planning

URL **stable** (ce dépôt GitHub Pages) devant un backend de démonstration local
dont l'URL publique (quick-tunnel Cloudflare) peut changer à chaque redémarrage.

## Adresses stables

- Site / point d'entrée : <https://acollenne-ux.github.io/easyplanning-relay/>
  (redirige automatiquement vers le serveur de démonstration courant)
- APK Android : <https://acollenne-ux.github.io/easyplanning-relay/easy-planning-v2.apk>
  (alias `easy-planning.apk`)
- Découverte API (JSON, CORS `*`, mise à jour immédiate) :
  <https://raw.githubusercontent.com/acollenne-ux/easyplanning-relay/main/relay.json>

## Mécanisme

1. Backend démo local : `worker/scripts/demo-backend.mjs` (miniflare, workers réels
   8787/8788, état persistant `worker/.wrangler/demo/`) + `worker/scripts/demo-proxy.mjs`
   (8899 : statique APK + SPA `app/dist` + `/api/*` + `/cal/*`).
2. Un quick-tunnel Cloudflare (`--protocol http2`, DNS vérifié) expose le proxy 8899.
3. `worker/scripts/keep-demo-alive.sh` (cron `@reboot` + `*/5`) :
   - relance uniquement les processus easy planning morts (backend, proxy, tunnel) ;
   - vérifie la résolution DNS (1.1.1.1) ET la santé HTTP avant de déclarer vivant ;
   - si le tunnel change d'URL (ou quota DNS Cloudflare atteint → repli serveo),
     met à jour `relay.json` ici via l'API GitHub.
4. L'APK et la SPA sont buildés avec `VITE_API_BASE=<tunnel courant>` **et**
   `VITE_RELAY_URL=<URL raw de relay.json>` : au démarrage, si la base compilée ne
   répond plus, le client lit `relay.json` et bascule sur l'URL courante (auto-heal
   borné, sans rebuild). Le défaut prod `https://easyplanning.app` est inchangé.

## Limites (honnêtes)

- La démo dépend de la machine locale allumée (cron `@reboot` la relance).
- Quota Cloudflare anonyme : 1 tunnel avec DNS par IP et par jour ; si un restart
   consomme le quota, le repli serveo prend le relais (même suivi via relay.json).
- Ceci est une DÉMO : pas de clés Stripe (paiement indisponible, extract 402 honnête),
  pas de vraie prod. La prod durable = Workers Paid + D1/R2/KV + domaine (notice de
  finalisation, étapes utilisateur, aucun paiement engagé ici).
