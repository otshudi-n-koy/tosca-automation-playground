# TOSCA vs Playwright — Comparatif des approches d'automatisation

> Rédigé par N'Koy OTSHUDI — QA Senior Automation Engineer (15 ans d'expérience)  
> Objectif : comparer deux philosophies d'automatisation complémentaires

---

## 1. Vue d'ensemble

| Critère | Tricentis TOSCA | Playwright |
|---|---|---|
| Approche | No-code / model-based | Code-first (TypeScript/JS/Python) |
| Courbe d'apprentissage | Accessible aux non-développeurs | Requiert des compétences en développement |
| Maintenance des tests | Centralisée via modules réutilisables | Via Page Object Model (POM) |
| Intégration CI/CD | Via Tricentis CI Connect | Native (GitHub Actions, Azure DevOps…) |
| Exécution parallèle | Oui (TOSCA Distributed Execution) | Oui (natif) |
| Reporting | TOSCA Reports / intégrations ALM | Allure, HTML natif, Azure Test Plans |
| Licence | Commerciale (coût élevé) | Open source (gratuit) |
| Communauté | Entreprise / support Tricentis | Large communauté open source |

---

## 2. Philosophie

### TOSCA — Model-Based Testing
TOSCA repose sur une abstraction des tests sous forme de **modules réutilisables** indépendants de l'interface. L'idée centrale : séparer les données de test de la logique de test, ce qui facilite la maintenance à grande échelle.

- Les **TestSteps** représentent des actions atomiques
- Les **Modules** encapsulent les éléments d'interface (équivalent des Page Objects)
- Les **TestCases** orchestrent les modules sans dupliquer la logique
- Les **TestSuites** organisent l'exécution par campagne

### Playwright — Code-Based Testing
Playwright offre un contrôle total via du code, avec une API riche pour interagir avec le navigateur. La flexibilité est maximale au prix d'une exigence technique plus élevée.

- **Page Object Model (POM)** pour la réutilisabilité
- **Fixtures** pour la gestion du contexte de test
- **Hooks** (beforeEach, afterAll) pour le cycle de vie
- Support natif du **multi-browser** (Chromium, Firefox, WebKit)

---

## 3. Cas d'usage privilégiés

### Quand choisir TOSCA ?
- Équipes mixtes (testeurs fonctionnels non-développeurs)
- Applications d'entreprise complexes (SAP, Salesforce, Oracle)
- Besoin de **risk-based testing** (couverture par risque métier)
- Environnements avec fort turnover : maintenance simplifiée
- Projets nécessitant une **traçabilité exigences ↔ tests** native

### Quand choisir Playwright ?
- Équipes orientées développement
- Applications web modernes (SPA, React, Angular, Vue)
- Besoin d'intégration CI/CD légère et rapide
- Budget limité (open source)
- Tests nécessitant une logique complexe (calculs, transformations de données)

---

## 4. Complémentarité

Les deux outils ne s'excluent pas. Un projet mature peut utiliser :
- **TOSCA** pour les tests fonctionnels métier pilotés par les équipes QA
- **Playwright** pour les tests techniques end-to-end pilotés par les développeurs

C'est d'ailleurs une tendance observée dans les grandes organisations qui cherchent à couvrir à la fois les profils techniques et fonctionnels.

---

## 5. Tableau de maturité personnelle

| Outil | Niveau | Contexte |
|---|---|---|
| Playwright | ✅ Expert | 3 ans — Schneider Electric (PLES), projets GitHub publics |
| Selenium | ✅ Avancé | Plusieurs missions bancaires et énergie |
| TOSCA | 🚧 En cours | Exploration active — trial, projets de démonstration |
| Postman / Newman | ✅ Avancé | Tests API, pipelines CI |
| NeoLoad | ✅ Intermédiaire | Tests de performance |

---

## 6. Ressources

- [Documentation officielle Tricentis TOSCA](https://documentation.tricentis.com)
- [Playwright Docs](https://playwright.dev)
- [TOSCA Community](https://community.tricentis.com)
- [Mon repo Playwright + Azure DevOps](https://github.com/otshudi-n-koy/playwright-azure-pipeline)

---

*Dernière mise à jour : juin 2026*
