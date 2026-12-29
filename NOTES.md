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

- 2026-12-02 — Facturation OK (501,17 € prélevés, bannière disparue, solde restant 1 000 € en prélèvement auto).
- 2026-12-02 — LANCEMENT : 2 campagnes LEPAVISTE + 6 groupes + 6 annonces activés ; iDem Rachat (23552678811) et iDem Épave (23814388539) mis en pause (réactivables).
- 2026-12-02 — Annonces Épave refusées par Google : « Numéro de téléphone dans le texte » + « Documents officiels et services publics (certificat requis) ». Corrigé : titre « Appelez le 01 89… », « Certificat de destruction », « Démarches prises en charge » et mentions « papiers » retirés des 6 annonces → en réexamen (jusqu'à 1 jour ouvré). Rachat diffuse (limité).
- Conversions au 02/12 : Appel site (transfert Google) Active, 8 ; Formulaire site Active, 2 ; Appels annonces Active.

- 2026-12-02 (14h30) — Check-up : bannière « Annonces non diffusées – effectuez un paiement pour régler le solde impayé » (solde 1 000 €) → plus aucune diffusion tant que le client ne paie pas. Extensions d'appel 01 89 70 19 14 éligibles sur les 2 campagnes ; fiche Google affiche 01 89 70 19 14 ; site OK. Lien annexe « Épaviste agréé » (/epaviste.html) refusé « destination non fonctionnelle » alors que la page répond 200 → à recontrôler.

- 2026-12-02 (21h) — À la demande de Miro : campagnes iDem Rachat + Épave RÉACTIVÉES, campagnes LEPAVISTE remises EN PAUSE (groupes/annonces restent activés, prêtes à relancer).

- 2026-12-09 — Rafraîchissement mots-clés (demande client) sur campagnes iDem actives :
  Épave (+15, exact/expression) : centre vhu agréé, épave scooter, épave voiture, épaviste île de france, enlèvement véhicule paris, épaviste choisy le roi / neuilly sur seine / boulogne billancourt / cergy / bobigny. (« épaviste val d'oise » refusé par Google : faux positif règle « drogues »).
  Rachat (+5) : rachat voiture [exact], vendre voiture en panne à un professionnel, reprise voiture accidentée.
  Exclus Épave : ferrailleur(s), recuper, cholet, epaveo, bullitt, case athis mons, rachat voiture pour pièce, les casses auto. Exclus Rachat : vendre sa/ma/une voiture [exact], ferrailleur, epaveo, recuper.
  Semaine 3-9/12 : 1 495 €, 20 vrais appels (~75 €/appel) — Épave 16 (~59 €), Rachat 4 (~139 €). Contrôle prévu 16/12.

- 2026-12-10 — Demande client (trop d'appels scooter) : 3 mots-clés scooter de l'Épave iDem mis en pause ; « scooter » + « scooters » exclus (expression) sur les 4 campagnes ; groupe LEPAVISTE « Épave - Scooter / moto » en pause. Moto non exclu (à confirmer avec le client).

## Constats (25/11, source Google Ads via Windsor, EUR)
- Dépense stable ~1 100-1 200 €/sem. ; depuis le 02/11 : clics -35 %, conversions -50 %, part d'impr. ~30 % → 10 %, CPC ~4,90 → 6,50 €.
- 20/11 : iDem ajoute des mots-clés exclus ; 23/11 : campagne Épave sortie de la stratégie « CPC max Enlèvement ».
- Solde impayé 580,02 € (carte refusée) — le client doit régler.

- 2026-11-25 — Clic Appeler site, Clic WhatsApp site et Contact (mal configurée, plus de pings) passés en **secondaires**.
  Retour arrière : Objectifs > Toutes les conversions > l'action > Paramètres > Optimisation des actions > Principale.
  Impact : les campagnes iDem (Max conversions) repartent en apprentissage, et le nb de « conversions » affiché va chuter (normal).
- 2026-11-25 — Vérifié en live : main.js v=11 servi, config numéro de transfert active, remplacement texte + liens tel: testé OK.

- 2026-11-26 — Test formulaire contact envoyé (TEST Miro) → « Demande envoyée ✓ » : FormSubmit activé.
- 2026-11-26 — Fiche Google « L'epaviste IDF » : accès Administrateur d'Endy Lesueur (iDem) supprimé. Reste : propriétaire lepaviste.iledefrance@gmail.com.
  Pas de Search Console ni de GA4 sur le compte du client. 2e fiche « L'epaviste ile de france » suspendue (utilisateurs non vérifiés).

## Plafonds
- Compte : 160 €/jour (~4 870 €/mois), validé par le client le 25/11.
- 26/11 : inversion validée par Miro (objectif = volume d'appels) → Rachat 100 €/j · Épave 60 €/j.

## Nouvelles campagnes (créées le 26/11 via Windsor, EN PAUSE)
| Campagne | ID | Budget | Enchères |
|---|---|---|---|
| LEPAVISTE - Rachat véhicule (nov. 2026) | 24551990111 | 100 €/j | Max clics, CPC max 5 € |
| LEPAVISTE - Enlèvement épave (nov. 2026) | 24558170305 | 60 €/j | Max clics, CPC max 5 € |
- Ciblage Île-de-France (20321), français. Groupes (en pause) : Rachat panne/HS 206132379047 · Rachat accidentée/épave 197709541570 · Rachat tout véhicule/en l'état 201134768103 · Épave enlèvement 204062042844 · Épave se débarrasser 202304050493 · Épave scooter/moto 201134773663
- 101 mots-clés exact + expression (aucun large), liste dans ads/keywords.json ; textes d'annonces dans ads/ads.json (6 RSA en pause)
- Extensions : appel 01 89 70 19 14, 4 liens annexes, 4 accroches par campagne ; 20 mots-clés exclus par campagne
- Pour lancer : activer campagne + groupes + annonces (Windsor demande confirmation), puis mettre en pause les campagnes iDem.
- Contrôle prévu : J+3 (diffusion, termes de recherche), J+14 (appels / coût par appel vs ~100 € historique)

## Historique mots-clés (toute la période, extrait Google Ads le 26/11)
Seule mesure fiable : « Appels à partir des annonces » (bouton Appeler de l'annonce, ≥ 60 s). Appels depuis le site non mesurés avant le 25/11.
- Compte : 21 753 € dépensés, 215 vrais appels annonces (~100 €/appel).
- Rachat : ~12 800 €, ~150 appels (~85 €/appel). Épave : 6 747 €, 39,5 appels (~170 €/appel).
- Rachat top : "rachat tout vehicule" 2 923 €/51 · rachat voiture en l'état 1 180/12 · rachat d'épave 959/10,5 · [rachat voiture accidentée] 802/9 · [rachat vehicule en panne] 498/6,5 · "rachat voiture en panne" 499/5,5 · [rachat voiture hs] 363/5 · vendre véhicule en panne 321/5 · vendre voiture hs 212/4 · [vendre voiture non roulante] 311/4 · [rachat voiture non roulante] 130/3 · [rachat voiture sans carte grise] 126/3
- Épave top : "céder un véhicule" 465/8 · "se débarrasser voiture" 333/5 · "epaviste scooter" 558/4 · "auto epave" 443/3 · "enlèvement épave" 250/2 · "ramassage epave voiture" 198/2 · "enlèvement d épave" 170/2 · [epaviste 78] 71/2
- Gaspillage (0 appel) : "mise en destruction vehicule" 233 · "epaviste agree" 149 · "vhu agréé" 135 · [epaviste] 132 · "mettre sa voiture en destruction" 122 ; "centre vhu agree" 454 €/1 seul appel

## Points à signaler
- 2026-11-26 — Tél fiche Google passé de 06 68 35 25 38 à 01 89 70 19 14 (en examen Google, ~10 min). Site + extension d'appel Google Ads déjà sur 01 89 70 19 14.
- Facturation Google Ads toujours en échec au 26/11

## À faire
- L'objectif « Envoi de formulaire de lead » n'est utilisé que par 1 campagne sur 3 (objectifs par campagne) → la nouvelle campagne doit utiliser les objectifs par défaut du compte
- Test d'envoi du formulaire (avec accord) pour vérifier l'activation FormSubmit
- Nouvelle campagne Search propre (via Windsor) + plafonds budget à fixer avec Miro
- Pixel Meta (ID à récupérer dans le BM du client)

## Campagne PureTech / TCe (demande client 13/12) — CRÉÉE 13/12, EN PAUSE
- Demande : cibler le rachat de véhicules à moteur Peugeot/Citroën/Opel 1.2 PureTech et Renault/Dacia 1.2 TCe.
- Structure : campagne dédiée « LEPAVISTE - Rachat moteur PureTech / TCe » (Search, IDF, fr, max clics CPC max 5 €), séparée de la campagne Rachat iDem (CPA cible + budget partagé = groupes niche étouffés, pas mesurables).
- Groupes : PureTech (28 mots-clés) · TCe (24 mots-clés), exact + expression, toujours avec intention de vente (rachat/vendre/reprise). 30 négatifs (réparation, garage, rappel, prise en charge, indemnisation, avocat, forum, achat/occasion, scooter…).
- 1 RSA par groupe, sans numéro ni « certificat/démarches/papiers ». Marques (208, Clio…) dans le texte : risque de limitation Google, à surveiller.
- Détail complet : ads/puretech-tce.json
- 13/12 créée via Windsor (« vasy crée la » de Miro) : campagne 24633840913, budget 20 €/j, max clics CPC max 5 €, IDF 20321, fr.
- Groupes (en pause) : Rachat - PureTech 205713723551 (28 mots-clés) · Rachat - Renault TCe 202483996963 (24 mots-clés). 30 négatifs campagne.
- Annonces (en pause) : 834529901886 (/rachat/puretech) · 834665483510 (/rachat/renault-tce), URL https://lepaviste-idf.fr/
- Extensions liées : appel 01 89 70 19 14, liens annexes Estimation gratuite / Zones / Nos services, accroches Paiement immédiat / Enlèvement gratuit 24h / 7j/7 en IDF. Exclus : lien « Épaviste agréé » (refusé), accroche « Papiers gérés pour vous » (risque documents officiels).
- Pour lancer : budget validé par le client → activer campagne + 2 groupes + 2 annonces (Windsor demande confirmation).
- Option : bloc « Rachat PureTech / TCe moteur HS » sur la landing (pertinence + niveau de qualité).
- Contrôle : termes de recherche à J+7/10 (volume de niche faible attendu, non vérifié).

## 19/12 — Exclusion « fourrière » (demande client)
- Ajout négatifs expression « fourrière », « fourriere », « fourrières » sur les 5 campagnes : iDem Épave 23814388539, iDem Rachat 23552678811, LEPAVISTE Épave 24558170305, LEPAVISTE Rachat 24551990111, LEPAVISTE PureTech/TCe 24633840913.
- Raison : appels non pertinents (gens qui cherchent à récupérer leur véhicule en fourrière).

## 20/12 — Réallocation budget (demande Miro)
- Constat 6–19/12 : iDem Épave 1 664 € / 21 appels (~79 €/appel) ; iDem Rachat 902 € / 7 appels (~129 €/appel, part d'impressions 13 %, bridée par CPA cible).
- iDem Rachat 23552678811 → EN PAUSE.
- iDem Épave 23814388539 : budget 120 → 150 €/j (le budget réel était 120, pas 100).
- LEPAVISTE Épave 24558170305 : budget 60 → 50 €/j, campagne ACTIVÉE (groupe scooter 201134773663 reste en pause).
- Point d'attention : les 2 campagnes Épave ciblent des mots-clés proches → elles se partagent les enchères ; comparer coût/appel des deux à J+7 (27/12).
- Retour arrière : enable_campaign 23552678811 ; budgets 120 / 60 ; pause_campaign 24558170305.

## 21/12 — Refus « Documents officiels et services publics » (GOVERNMENT_DOCUMENTS_AND_OFFICIAL_SERVICES)
- Constat : LEPAVISTE Épave 24558170305 → 2 annonces REFUSÉES, quasi tous les titres/descriptions signalés (même neutres) ; iDem Épave : 1 annonce sur 3 limitée (831891655141), les 2 autres approuvées.
- Fait (« vasy » de Miro) : retrait de « agréé », « Centre VHU », « carte grise » de 7 annonces (Épave 832866921488, 832730631498 ; Rachat 832866997358, 832785069055, 832867009136 ; PureTech 834529901886 ; TCe 834665483510). Textes à jour dans ads/ads.json et ads/puretech-tce.json.
- Extensions retirées : sitelink « Épaviste agréé » + accroche « Papiers gérés pour vous » sur LEPAVISTE Épave et LEPAVISTE Rachat (assets conservés, re-liables).
- Hypothèse : Google classe aussi via la landing (section « Les papiers » : carte grise, non-gage, certificat de destruction, « agréé préfecture »). Si refus persiste → recours dans Google Ads et/ou alléger ce vocabulaire sur la landing (non fait, à valider).
- Contrôle : statut des annonces le 22/12.

## 21/12 — Vérif post-correction + suivi automatique
- Statut 21/12 17h : LEPAVISTE Épave → 2 annonces passées de DISAPPROVED à APPROVED_LIMITED (diffusent), campagne en apprentissage. iDem Épave : 2 annonces APPROVED, 1 APPROVED_LIMITED.
- Tâche planifiée « Suivi Google Ads L'Épaviste IDF » (trig_01ARfjUci9AQnFmAg9uF48my) : tous les jours 8h57, lecture seule via Windsor, rapport court + alertes ; le lundi, termes de recherche à exclure. Notification push.
- 21/12 — Choix du client : tourner UNIQUEMENT en Épave (objectif volume d'appels). Rachat iDem, LEPAVISTE Rachat et PureTech/TCe restent en pause jusqu'à nouvel ordre.
- 21/12 — Landing : bloc service « Motos et scooters » remplacé par « Sous-sols et parkings – Camion adapté aux accès difficiles » ; option « Moto ou scooter » retirée du formulaire (demande client : plus d'appels scooter).
- 23/12 — Landing : mention « entreprise privée, sans lien avec l'administration, aucune démarche administrative facturée » ajoutée (section Les papiers + pied de page des 3 pages), suite au guide Google (règle Documents officiels : site privé à identifier clairement, frais de service vs frais officiels).
- 23/12 — Constat : LEPAVISTE Épave 24558170305 en PAUSE (pas via Windsor — modif manuelle dans Google Ads), 50 € dépensés 20–21/12, 0 appel ; statut HAS_ADS_DISAPPROVED de nouveau. iDem Épave 20–23/12 : ~561 € / 14 appels (~40 €/appel).
- 28/12 — Préparation recours Google (Documents officiels) : badge hero « Papiers pris en charge » → « Entreprise privée, sans frais cachés » ; alt « Logo officiel Centre VHU agréé » → « Logo Centre VHU agréé » (3 pages) ; section papiers : distinction frais de service (0 €) / démarches officielles gratuites auprès de l'administration ; mention « entreprise privée » ajoutée sous le titre de epaviste.html.

## 28/12 — Landing n°2 : enlevement-epave.html (+ v2.css)
- But : 2e version de landing, inspirée de la structure de epavisteidf-pro.fr (textes originaux, rien de copié), pour tester en Google Ads contre index.html.
- URL : https://lepaviste-idf.fr/enlevement-epave.html (pas dans le menu : page d'atterrissage pour les annonces).
- Sections : hero clair photo + formulaire (choix Enlèvement / Rachat), bande chiffres réels (5,0/5 · 36 avis, 1–2 h urgences, 8 départements, 0 €), « on vérifie tout avant d'envoyer le camion », « sommes-nous le bon interlocuteur » (exclut dépannage route, fourrière, garage/pièces), réparer / vendre / enlever, 3 étapes, avis (repris de index), 8 départements, FAQ, bande d'appel, pied de page.
- Même suivi que index : main.js (gtag, numéro de transfert, conversions appel/WhatsApp/formulaire). Le mail FormSubmit indique la page d'origine (champ Page) et le « Type de demande ».
- Vocabulaire limité côté documents officiels (règle Google) ; mention entreprise privée en hero + pied de page.
- 29/12 — Constat : budget iDem Épave passé à 200 €/j (modif faite directement dans Google Ads, pas via Windsor). 26–29/12 (29 partiel) : ~924 € / 15 appels (~62 €/appel). 27/12 : 0 € dépensé (cause inconnue, à vérifier facturation). Statut : limitée par le budget + 1 annonce limitée (documents officiels).
