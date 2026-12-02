# Booster Perso — pub quotidienne

> ⏸ ARRÊTÉE le 02/12/2026 à la demande de l'utilisateur : la tâche quotidienne fait désormais Kaïs POS (voir pubs/kaispos/README_QUOTIDIEN.md).

Marque : **Booster Perso** — https://booster.perso.bf (projet Lovable « Boost Social Hub », id `0dab0fcd-a6cf-4bcd-8de3-f560cb2db5d8`, espace « Assane's Lovable »).
Dossier Drive : « Booster Perso - Pubs » (id `1XU4MiY8W5iROsNOVfYTQOBwVAK5jkvwE`).

## Faits vérifiés (à re-vérifier dans le projet Lovable avant chaque vidéo)
- Accroche du site : « Boostez vos Abonnés, Likes et Vues rapidement ! »
- +10 réseaux : TikTok, Facebook, Instagram, YouTube, Telegram, Snapchat, Spotify, Twitter/X, SoundCloud…
- Disponible dans 14 pays africains. Basé à Ouagadougou.
- Paiement Mobile Money : Orange, Moov, MTN, Wave (+ carte selon la page paiement).
- Commande en 3 étapes sur /commander : 1 Service (plateforme + service) → 2 Détails (lien + quantité) → 3 Paiement. Suivi de commande sur /suivi (code BP-…).
- Parrainage (vérifié 24/11, src/pages/Referral.tsx) : 2 % par commande payée via le lien, retrait Mobile Money dès 500 FCFA, validé sous 24–72 h ouvrées.
- Pages : /parrainage (parrainage), /partenaire (revendeurs), /docs (API revendeur), /faq.
- Prix (base my_services via Lovable query_database, 28/11/2026 ; prix = sale_price_fcfa par min_qty) : TikTok Video Vues HQ 200 FCFA/1000, Abonnés Facebook afrique 350 FCFA/100, Instagram Likes 200 FCFA/100. Les prix changent : toujours re-vérifier. Promo : colonnes promo_price_fcfa/promo_starts_at/promo_ends_at (bannière « BLACK FRIDAY » affichée seulement si une promo est active ; aucune le 28/11).
- Ne jamais inventer : prix, délais, garanties (« abonnés réels », « sans chute »…) ou promo non présents dans le projet.

## Charte
Fond bleu nuit #14172A, dégradé #9B3FE6 → #E03AD6, jaune #FFC83D pour le mot prononcé. Logo : rond dégradé 🚀 + « BOOSTER / PERSO ».
Modèle : `pubs/booster-perso/episode.json` (champ `css` = charte, `panel` = panneau CTA des formats 4:5 / 1:1 / 16:9).
Personnages : naïf = assets/avatar_cutout.png (voix David `qGwq3bbZd3aOEpsBcuc6`), expert/pote = assets/perso_bleu_cutout.png (voix Dave `mQS95w8LbLFsF6QihxDH`), eleven_v4, 1 prise par réplique.

## Banque d'angles (en faire tourner un différent chaque jour)
1. Sketch problème → solution (fait le 21/11 : bloqué avant 1 000 abonnés pour les lives)
2. Tuto express : « Commander en 60 secondes » (les 3 étapes du site, écran par écran)
3. Révélation de prix : « Combien coûtent 1 000 vues TikTok ? » (prix réel vérifié)
4. Idée reçue vs réalité / FAQ : « Il faut mon mot de passe ? Non, juste le lien »
5. Suivi de commande en direct (page /suivi, barre de progression)
6. Parrainage : gagne en invitant tes amis (/parrainage)
7. Deviens revendeur / partenaire (/partenaire, API)
8. Commerçant / boutique qui booste sa page Facebook avant une promo (⚠ le site précise qu'un boost ne garantit pas plus de clients : ne jamais promettre de ventes)
9. Artiste : booster les vues de son clip YouTube / Spotify
10. Compteur avant/après animé (sans promettre de résultat précis)
11. « Attendre 6 mois ou lancer ton compte aujourd'hui ? »
12. Paiement local : Orange, Moov, MTN, Wave — pas besoin de carte
13. 14 pays : tour des drapeaux, « dispo chez toi aussi »
14. Promo du moment (uniquement si une promotion active existe dans le projet)
Tour 1 terminé le 01/12 (tous les angles faits sauf 14 : aucune promo active). Tour 2 : reprendre les angles dans un nouveau format (micro-trottoir, avant/après écran partagé, top 3, POV, conversation…) et ne faire 14 que si une promo est active dans my_services. Moteur : data-count="de,à,début,durée" (compteur animé) disponible dans template_dialogue.html.
Formats possibles : sketch à 2 persos, explainer à cartes (1 voix), « POV », top 3, question-réponse.
Interdit : faux témoignages présentés comme réels, faux avis clients, chiffres inventés.

## Journal (un angle ne revient pas avant d'avoir fait le tour)
| Date | Angle | Format | Fichier |
|------|-------|--------|---------|
| 2026-11-21 | 1. Bloqué avant 1 000 abonnés pour les lives | Sketch 2 persos | pub_booster-perso*.mp4 |
| 2026-11-21 (matin) | 4. Idées reçues (mot de passe, carte, inscription) | Explainer 1 voix, vrai/faux | 2026-11-21/bp_2026-11-21_idees-recues*.mp4 |
| 2026-11-22 | 2. Tuto express « commander en 60 s » | Sketch 2 persos chrono | 2026-11-22/bp_2026-11-22_commander-60s*.mp4 |
| 2026-11-23 | 7. Deviens revendeur / partenaire | Explainer 1 voix, top 3 + niveaux | 2026-11-23/bp_2026-11-23_partenaire*.mp4 |
| 2026-11-24 | 6. Parrainage (2 %, retrait dès 500 FCFA) | Sketch 2 persos | 2026-11-24/bp_2026-11-24_parrainage*.mp4 |
| 2026-11-25 | 13. 14 pays (tour des drapeaux) | Explainer 1 voix | 2026-11-25/bp_2026-11-25_14-pays*.mp4 |
| 2026-11-26 | 9. Artiste : sortir son clip du quartier | Sketch 2 persos, 4 étapes | 2026-11-26/bp_2026-11-26_artiste-clip*.mp4 |
| 2026-11-27 | 5. Suivi de commande en direct (src/pages/Suivi.tsx vérifié) | POV 1 voix (Hugo), maquette téléphone | 2026-11-27/bp_2026-11-27_pov-suivi*.mp4 |
| 2026-11-28 | 3. Révélation de prix (prix DB du jour) | Sketch 2 persos, jeu « Devine le prix » | 2026-11-28/bp_2026-11-28_devine-le-prix*.mp4 |
| 2026-11-29 | 11. Attendre ou te lancer aujourd'hui ? | Explainer 1 voix (Hugo), écran partagé « 2 chemins » | 2026-11-29/bp_2026-11-29_deux-chemins*.mp4 (livrée en retard le 30/11, worker redémarré) |
| 2026-11-30 | 12. Paiement local (moyens selon le pays, vérifié serviceContent.ts) | Sketch 2 persos, conversation messagerie | 2026-11-30/bp_2026-11-30_paiement-local*.mp4 |
| 2026-12-01 | 10. Compteur avant/après (page Suivi, chiffres d'exemple marqués) | Explainer 1 voix (Dave), compteur animé | 2026-12-01/bp_2026-12-01_compteur*.mp4 |
| 2026-12-02 | Tour 2 · 6. Parrainage (2 %, retrait dès 500 FCFA, revérifié) | Micro-trottoir joué (mention « sketch »), 2 persos | 2026-12-02/bp_2026-12-02_micro-trottoir-parrainage*.mp4 |
