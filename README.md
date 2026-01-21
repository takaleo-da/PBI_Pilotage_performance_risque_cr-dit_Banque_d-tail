# 📊 Projet Power BI – Pilotage de la Performance et du Risque de Crédit (Banque de Détail)

## 🎯 Aperçu

Ce projet **end-to-end** a été réalisé sur **Power BI** pour analyser la **performance des agences bancaires** et le **risque de crédit** dans une banque de détail. Il couvre l’ensemble du processus, depuis l’ingestion des données jusqu’à la visualisation décisionnelle.

Le projet met en œuvre :
- une **architecture en étoile** pour modéliser les données,
- des **mesures DAX** pour l’analyse des risques et des encours,
- un **modèle RLS** pour la gestion de la sécurité des données,
- des **rapports Power BI** dynamiques pour le pilotage des agences et du risque de crédit.

Les données ont été générées à l'aide d'un **script Python** pour simuler des données bancaires réalistes sur **36 mois** (2023-2025).

---

## 🏗️ Architecture

### Sources
- Données transactionnelles (**CSV** générées par Python)
- Données historiques des prêts (**SQL / API**)

### Traitements
-  nettoyage et préparation des données (Power Query)

### Consommation
- Modèle sémantique **Power BI**
- Rapports interactifs sur la performance commerciale et le risque

### Orchestration
- **Power BI Service** pour la publication et le rafraîchissement automatisé
- **RLS (Row-Level Security)** pour sécuriser l’accès aux données selon les agences et les régions

---

## 🧱 Modèle de données 

### Faits
- `fact_transactions`
- `fact_loans`
- `fact_loan_events`

### Dimensions
- `dim_date`
- `dim_agency`
- `dim_customer`
- `dim_product`
- `dim_loan_type`

➡️ Modèle optimisé pour **l’analyse des risques**, la **performance des agences**, et la **lisibilité métier**.

---

## 📊 Rapports Power BI

### Rapport principal
- **Encours de dépôts** par agence et segment de clients
- **Performance des crédits** (encours et montants en défaut)
- **Risque de crédit** (PAR30, NPL Ratio)
- Slicers dynamiques : **Région**, **Agence**, **Date**

### Rapport secondaire
- **Analyse du risque** par région et niveau de retard (DPD)
- **Répartition des crédits** par type de prêt et statut

---

## 🔄 Automatisation & Suivi

- Orchestration complète via **Power BI Service** (rafraîchissement automatique)
- **RLS** pour la gestion des droits d’accès par région et agence
- Notification des erreurs via **Teams / Outlook** en cas de problème avec les rafraîchissements

---

## 🛠️ Stack technique

- **Power BI**
- **DAX**
- **Power Query**
- **Row-Level Security (RLS)**
- **Python** (génération de données)
- **SQL / API** (données de prêts)
- **Power BI Service** (publication et automatisation)

---

## 🚀 Points clés à retenir

- Architecture **moderne et performante** pour l’analyse bancaire
- **Séparation claire des responsabilités** (préparation des données / analyse / visualisation)
- **Sécurisation des données** grâce à RLS (Row-Level Security)
- **Automatisation complète** avec Power BI Service
- **Données générées par script Python** pour une simulation réaliste des données bancaires

---

## 👤 Auteur

**Léonard TALA KAFFO**  
Analytics Engineer / Data Analyst  
Projet réalisé sur **Power BI**
