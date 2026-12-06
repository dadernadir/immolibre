# Point de version — v160 (06/12/2026)

**Version en ligne : v160** (`immolibre-deploy-v160.zip`). **Prochaine version : v161.**
Toujours repartir du zip v160 (ou des fichiers de ce dépôt, identiques au zip v160 depuis le 06/12/2026).
`sw.js` : `CACHE_NAME = 'immolibre-v160'` → passer à `immolibre-v161`.

⚠️ Deux sessions travaillent sur le projet : l'une produit des zips, l'autre (« Check-up complet ») pousse sur la
branche GitHub `ccr-f1381ce0-0y9wxt`. Avant toute nouvelle version, partir du **dernier zip déployé**, pas d'une copie plus ancienne.

## Contenu de la v160 (corrections de l'audit SEO de la v159)
- Pages d'annonce régénérées : **449 pages = 449 annonces en ligne** (vérifié dans Supabase le 06/12).
  Retirées : 517, 739, 793 (bloquée par l'admin), 817. Ajoutées : 825 à 829.
- Titres d'annonce uniques : type, ville, chambres, surface, prix (ex. « Maison à vendre à Jodoigne — 4 ch. · 180 m² · 425 000 € ») ;
  plus de titre en double, plus d'adresse complète dans le titre (#579).
- Redirection 301 `/blog/vendre-maison-gre-a-gre-belgique.html` → URL sans `.html` (`netlify.toml`).
- Image de partage `og-immolibre.jpg` (1200×630) sur le blog ; descriptions FR raccourcies ; meta description de l'accueil raccourcie.
- Un seul `<h1>` par page (« Espace Agences » en `<h2>`, logo des articles NL, calculateur).
- `lastmod` sur toutes les adresses de `sitemap.xml` ; `suppression-compte.html` en `noindex`.
- JSON-LD : aucun « < » brut (générateur du dépôt).

## Reste à faire (v161)
- SEO mineur : 5 descriptions NL > 160 car. (epc, huis-snel-verkopen, index, notariskosten, studentenkot-belgie) ;
  titres de blog > 65 car. (ex. peb-belgique-guide-complet 88, blog/index 86) ; pas de version NL de l'article gré à gré.
- Accessibilité (restes de la v159) : `.meta` grises #888 et « libre » orange de l'index du blog FR/NL sous 4,5 de contraste ;
  pied de page de l'accueil (« TVA BE … » opacity .75, lien WhatsApp) ; calculateur : 4 menus sans `<label for>`, pas de `<main>`.
- Visites Google en baisse (≈ 160/semaine → ≈ 100 les 2 dernières semaines) : à vérifier dans Search Console (Nadir) ;
  après déploiement, renvoyer `sitemap-annonces.xml`.
- Régénérer les pages d'annonce à chaque version (`tools/gen_annonces.py`).

## Règles (inchangées)
Jamais de secret dans le site, le dépôt ou le chat · confirmer avant toute suppression définitive · ne rien supprimer
dans `originaux/` · pas d'annonce d'agence sur les réseaux sans abonnement + accord écrit · Nadir envoie lui-même les
messages · ne pas toucher au budget Meta · pas d'e-mail de tiers dans le dépôt · répondre en français.
