# Transmission Codex — SmartCo Acquisition RC1

## Référence

- Archive de référence (hors dépôt public) : `SMARTCO360-ACQUISITION-FINAL-RC1.zip`.
- Document de suivi : `SMARTCO360_STATE_ACQ_FINAL.md`.
- Version du module `smartco_acquisition` : `20.0.0.20.0`.
- Master historique CONS-09 : référence immuable de comparaison et retour arrière.
- **L'archive n'est pas présente dans ce dépôt public.** Ne pas prétendre avoir audité ses sources avant réception dans un environnement privé et autorisé.

## Mission de qualification technique, une fois les sources obtenues

1. Vérifier la somme SHA256 et l'intégrité de l'archive, et inventorier les modules.
2. Examiner les manifests et dépendances Odoo v20 ; installer et mettre à jour dans une base de recette isolée.
3. Exécuter les tests Python et JavaScript, puis `npm ci`, contrôle TypeScript et build React ; relever les blocages, sans maquiller les résultats.
4. Contrôler isolation multi-tenant, habilitations, CSRF, webhooks, idempotence, conservation des données et approbations humaines.
5. Contrôler le cycle Acquisition : radar, ICP, scoring, Company Brain, Sofia, inbox, BANT, calendrier, CRM, devis, CAC/ROI, quotas et pilotes.
6. Recetter les connecteurs Brevo, WhatsApp Cloud API, Jambonz et Stripe uniquement avec secrets de test, endpoints de test et autorisation explicite. Aucun envoi réel.
7. Vérifier l'absence de secrets, données clients/personnelles et fichiers volumineux avant toute publication.
8. Corriger via branches courtes et pull requests en brouillon. Préparer un rapport GO/NO-GO factuel, avec tests, défauts P0/P1/P2 et procédure de rollback.

## Critères de sécurité et livraison

- Ne jamais merger directement dans `main`.
- Ne jamais exposer les clés API, secrets, dossiers clients ou ZIP source dans ce dépôt public.
- Ne pas déclencher campagnes, messages, appels, facturation ou déploiement production.
- Signaler explicitement les parties déclaratives et les intégrations non opérationnelles.
