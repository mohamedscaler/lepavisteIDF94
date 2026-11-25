# L'Épaviste IDF — notes projet

Landing statique (GitHub Pages, domaine lepaviste-idf.fr chez IONOS).
Fichiers : index.html, epaviste.html, mentions-legales.html, styles.css, main.js.
Cache : incrémenter `?v=` sur styles.css et main.js à chaque modif (actuel : v=11).

## Contacts affichés
- Tél : 01 89 70 19 14 (tel:+33189701914)
- WhatsApp : 07 45 22 67 53 (wa.me/33745226753)
- Formulaires : FormSubmit AJAX → lepaviste.iledefrance@gmail.com (le client doit cliquer « Activate Form » dans le 1er mail)

## Suivi Google Ads (compte LEPAVISTE IDF 467-237-0252, balise AW-17410215001)
| Conversion | Label | Rôle |
|---|---|---|
| Appel site (numéro transfert Google) | P9kTCKTAsr8dENmY6-1A | principale — appels ≥ 60 s depuis le site |
| Formulaire site (envoi réussi) | l7QQCKfAsr8dENmY6-1A | principale — envoi FormSubmit OK |
| Appels à partir des annonces | (extension d'appel) | principale |
| Clic Appeler site | KVwACLfAsakdENmY6-1A | secondaire — simple clic bouton |
| Clic WhatsApp site | IJ4oCLrAsakdENmY6-1A | secondaire — simple clic bouton |

Numéro de transfert : main.js appelle `gtag('config', …/P9kT…, {phone_conversion_number, phone_conversion_callback})`
et remplace texte + liens tel: uniquement pour les visiteurs venus d'une annonce.

## Journal des modifs (Google Ads + site)
- 2026-11-25 — DNS IONOS : A @ → IPs GitHub Pages, CNAME www → mohamedscaler.github.io. Site en ligne en HTTPS.
- 2026-11-25 — Accès iDem (endy.lesueur@idem-agency.fr) supprimé du compte Google Ads.
- 2026-11-25 — Création conversions « Appel site (numéro transfert Google) » et « Formulaire site (envoi réussi) ».
  Pourquoi : les 85 « conversions » de novembre étaient surtout des clics sur boutons (9 vrais appels annonces).
  À contrôler le 2026-12-02 : statut « Active » + premiers appels/formulaires remontés.
- 2026-11-25 — Code : formulaire envoie le nouveau label, numéro de transfert Google, cache v=11.

## Constats (25/11, source Google Ads via Windsor, EUR)
- Dépense stable ~1 100-1 200 €/sem. ; depuis le 02/11 : clics -35 %, conversions -50 %, part d'impr. ~30 % → 10 %, CPC ~4,90 → 6,50 €.
- 20/11 : iDem ajoute des mots-clés exclus ; 23/11 : campagne Épave sortie de la stratégie « CPC max Enlèvement ».
- Solde impayé 580,02 € (carte refusée) — le client doit régler.

## À faire
- Passer Clic Appeler / Clic WhatsApp / Contact en secondaires (fait le 25/11 si coché ci-dessous)
- Nouvelle campagne Search propre (via Windsor) + plafonds budget à fixer avec Miro
- Pixel Meta (ID à récupérer dans le BM du client)
