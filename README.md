# Landing-Zone-AWS-multi--comptes
Concevoir la Landing Zone multi- comptes qui préparera DataHelix à une certification SOC 2 dans 6 mois.
Concevez et déployez en infrastructure as code une Landing Zone multi-
comptes (prod, staging, dev, security, log-archive) avec garde-fous, détection,
audit centralisé, baseline IAM et réseau. Livrez le code, la documentation et une
démonstration fonctionnelle.
Particularité de l'exercice : aucun compte AWS n'est utilisé. Vous déployez
contre un émulateur AWS qui tourne sur votre poste. Aucune dépense, aucune
carte bancaire. Vous prouvez les mêmes compétences d'architecture et de
_1
conformité qu'en conditions réelles, et vous chiffrez sur le papier ce que
coûterait la même Landing Zone sur AWS.
<p align="center">
  <img src="architecture-landing-zone.png" alt="Cloud Landing Zone Architecture — Windows Server 2025 & Debian MiniStack" width="100%">
</p>

# Cloud Landing Zone — Provisionnement IaC & Conformité CIS

> Orchestration multi-OS (**Windows Server 2025** $\leftrightarrow$ **Debian / MiniStack** via tunnel SSH), déploiement **Terraform**, contrôle de conformité **CIS** (**Checkov** & **Trivy**) et traçabilité d'audit **S3 / Organizations**.
