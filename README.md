# 📊 Back-Office Data Audit & Quality Control

## 🎯 Objectif du projet
En tant que **Gestionnaire Back-Office** ou **Technicien Support / Exploitation**, la fiabilité des données saisies ou importées dans l'ERP/CRM est critique.  
Ce projet fournit un pipeline d'audit et de contrôle qualité permettant de :
1. **Détecter automatiquement les anomalies** dans des fichiers clients/dossiers (doublons, champs obligatoires manquants, formats SIRET / IBAN / Email / Téléphone erronés, incohérences de dates ou de montants).
2. **Séparer les flux** : génération d'un fichier propre prêt pour l'intégration (`data/cleaned/`) et d'un fichier de rejets motivés pour correction manuelle.
3. **Produire un rapport d'audit clair** (`reports/`) avec indicateurs de conformité (taux de complétude, top anomalies).

---

## 📂 Structure du dépôt

- [`data/raw/`](data/raw/) : Jeux de données bruts contenant des erreurs typiques de saisie back-office.
- [`data/cleaned/`](data/cleaned/) : Données nettoyées, normalisées et validées.
- [`src/audit_pipeline.py`](src/audit_pipeline.py) : Script principal d'analyse, nettoyage et export des fichiers.
- [`src/validators.py`](src/validators.py) : Fonctions de contrôle métier (expressions régulières, vérification de clé Luhn/SIRET, normalisation téléphone/code postal).
- [`excel-templates/checklist-controle.md`](excel-templates/checklist-controle.md) : Procédure opératoire pour le contrôle croisé sous Excel (`RECHERCHEX`, `NB.SI.ENS`, Power Query).
- [`reports/exemple-rapport-anomalies.md`](reports/exemple-rapport-anomalies.md) : Exemple de compte-rendu d'audit transmis à l'équipe métier.

---

## 🛠️ Compétences mobilisées
- **Rigueur Back-Office :** Contrôle de conformité documentaire, rapprochement de données, traitement des rejets.
- **Bureautique avancée & Data :** Excel (formules de contrôle, tableaux croisés dynamiques), Python (Pandas / CSV) pour le traitement de gros volumes.
- **Traçabilité :** Journalisation claire des corrections et des anomalies.
