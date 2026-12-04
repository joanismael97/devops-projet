# Politique de sécurité

## Versions maintenues

Seule la dernière release publiée sur ce dépôt reçoit des correctifs de sécurité.

## Signaler une faille

Ne décrivez jamais une faille dans une issue publique.
Utilisez l'onglet **Security** → **Report a vulnerability** de ce dépôt.
Nous répondons sous 72 heures.

## Contrôles automatiques

| Contrôle | Outil | Quand | Bloquant |
| :--- | :--- | :--- | :--- |
| Secrets | Secret scanning / Push protection + gitleaks (`v2.3.9` épinglé) | Au push, à chaque PR et sur `main` | Oui (push protection, ruleset et `deploy-staging`) |
| Dépendances | `npm audit --audit-level=high`, `dependency-review`, Dependabot | À chaque PR, push et en continu (alertes) | Oui dès gravité High (CI et ruleset) |
| Analyse du code | CodeQL (`security-extended`) | À chaque PR et push sur `main` | Oui dès gravité High (ruleset) |
| Durcissement | `helmet`, `express-rate-limit`, limite JSON 10 ko + test de fumée | Tests unitaires (CI) et déploiements staging/prod | Oui (CI et déploiement) |
| Provenance | SBOM CycloneDX (`npm sbom`) + `actions/attest-build-provenance` | À chaque build sur `main` | Traçable et vérifiable (`gh attestation verify`) |
