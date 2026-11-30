# Rapport mensuel des CSA — Garde Républicaine

Application web de saisie et de validation du rapport mensuel d'activités des centres de santé de la Garde Républicaine (Plateau, Treichville, Yamoussoukro).

- **Page :** `index.html` (publiée par GitHub Pages).
- **Données :** base Supabase sécurisée (tables `rm_*`), accès par e-mail et mot de passe, rôles validés par l'administrateur.
- **Circuit :** agent de saisie → Médecin-chef → Bureau Santé (collecte) → Chef Bureau Santé.
- **Maintien :** la tâche `.github/workflows/maintien-supabase.yml` interroge la base toutes les 6 heures pour éviter la mise en pause de l'offre gratuite.

Le code est public ; les données ne le sont pas (protégées par mot de passe et par les règles de la base).
