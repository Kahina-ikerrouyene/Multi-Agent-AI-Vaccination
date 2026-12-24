<div align="center">

# Vacci'Assist

### Assistant intelligent multi-agents pour un centre de vaccination

![Python](https://img.shields.io/badge/Python-1E293B?style=for-the-badge&logo=python&logoColor=FFD43B)
![CrewAI](https://img.shields.io/badge/CrewAI-1E293B?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-1E293B?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-1E293B?style=for-the-badge)
![FAISS](https://img.shields.io/badge/FAISS-1E293B?style=for-the-badge&logo=meta&logoColor=60A5FA)
![Vision](https://img.shields.io/badge/Computer_Vision-1E293B?style=for-the-badge)

**Agentic AI • Generative AI • Multi-Agent Systems • Automation**

Projet universitaire — Master 2 Intelligence Artificielle  
Centrale Lille & Université de Lille · 2026

</div>

---

## Présentation

Vacci'Assist est un assistant intelligent reposant sur une architecture multi-agents, conçu pour accompagner les utilisateurs dans leurs démarches auprès d'un centre de vaccination fictif situé à Lille.

Le projet combine intelligence artificielle générative, recherche documentaire, vision par ordinateur et automatisation de processus métier.

Son objectif est de permettre à plusieurs agents spécialisés de collaborer pour traiter une demande utilisateur, tout en conservant des mécanismes de contrôle, de validation humaine et de confidentialité.

> Projet réalisé dans un cadre académique avec des données entièrement fictives. Ce prototype n'est pas destiné à un usage médical réel.

---

## Objectifs

- Concevoir une architecture composée d'agents intelligents spécialisés.
- Automatiser la vérification des critères d'éligibilité.
- Interroger une base documentaire grâce au RAG.
- Extraire des informations à partir d'images de carnets de vaccination.
- Automatiser la gestion des rendez-vous.
- Intégrer des mécanismes de validation humaine.
- Encadrer les actions des agents par des règles métier explicites.

---

## Architecture du système

```mermaid
flowchart TD
    U[Utilisateur] --> M[Manager CrewAI]

    M --> A[Recherche documentaire]
    M --> B[Lecture du carnet]
    M --> C[Éligibilité]
    M --> D[Gestion des rendez-vous]

    A --> R[RAG et FAISS]
    B --> V[Modèle de vision]
    V --> H[Validation humaine]

    C --> S[Serveur MCP]
    D --> S
    H --> S

    S --> P[Règles métier Python]
    P --> DB[(Données fictives)]

    style M fill:#164E63,color:#ffffff
    style S fill:#1E3A5F,color:#ffffff
    style H fill:#115E59,color:#ffffff
    style P fill:#1E3A5F,color:#ffffff
```

*Schéma fonctionnel simplifié du système.*

---

## Fonctionnalités principales

### 01 — Recherche documentaire

Mise en place d'une architecture RAG permettant de répondre aux questions des utilisateurs à partir des documents du centre.

- Découpage et préparation du corpus documentaire.
- Génération d'embeddings.
- Indexation vectorielle avec FAISS.
- Recherche sémantique.
- Gestion des questions hors sujet.

### 02 — Lecture intelligente des carnets

Exploitation d'un modèle de vision pour extraire les informations présentes sur des carnets de vaccination fictifs.

- Identification des informations pertinentes.
- Extraction et normalisation des dates.
- Gestion des informations illisibles.
- Validation humaine avant enregistrement.

### 03 — Vérification de l'éligibilité

Implémentation de règles métier déterministes en Python afin de contrôler les conditions d'éligibilité définies dans le cadre du projet.

- Vérification des données renseignées.
- Contrôle de la cohérence des dates.
- Détection des doublons.
- Prise en compte de l'historique fictif.
- Blocage des réservations non éligibles.

### 04 — Gestion des rendez-vous

Automatisation des opérations de réservation grâce à des outils exposés via MCP.

- Consultation des disponibilités.
- Réservation d'un créneau.
- Annulation et déplacement d'un rendez-vous.
- Vérification de l'identité du titulaire.
- Gestion des conflits de réservation.

---

## Ma contribution au projet

Dans le cadre de ce travail collectif, ma contribution s'est principalement concentrée sur le développement de la logique métier, la vérification de l'éligibilité et la gestion des rendez-vous.

| Composant | Contribution |
|---|---|
| Serveur MCP | Exposition des outils métier avec FastMCP |
| Éligibilité | Implémentation des règles de décision en Python |
| Validation des données | Contrôle des dates et gestion des doublons |
| Rendez-vous | Réservation, annulation et déplacement |
| Identification | Gestion des homonymes et contrôle du titulaire |
| Tests | Vérification des scénarios fonctionnels et des cas limites |
| Confidentialité | Contrôle des opérations sur les données du registre |

Une attention particulière a été portée à la séparation entre le raisonnement des agents IA et l'exécution des règles métier.

Le modèle de langage intervient dans l'orchestration des tâches, tandis que les décisions critiques sont encadrées par des fonctions Python testables.

---

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Python | Développement et logique métier |
| CrewAI | Orchestration des agents intelligents |
| MCP | Communication entre les agents et les outils |
| FastMCP | Implémentation du serveur MCP |
| LLM | Compréhension et génération de langage |
| RAG | Recherche documentaire contextualisée |
| FAISS | Indexation et recherche vectorielle |
| Embeddings | Représentation sémantique des documents |
| Vision | Extraction d'informations depuis des images |

---

## Tests et validation

Le projet a fait l'objet de tests fonctionnels permettant de vérifier le comportement des composants indépendamment du modèle de langage.

| Scénario testé | Comportement attendu |
|---|---|
| Date invalide | Rejet de la donnée |
| Vaccination en double | Détection du doublon |
| Plusieurs patients homonymes | Demande de précision |
| Créneau déjà occupé | Conservation du rendez-vous initial |
| Titulaire incorrect | Refus de la modification |
| Information illisible | Absence de valeur inventée |
| Question hors sujet | Absence de réponse documentaire non pertinente |
| Action nécessitant une confirmation | Attente de la validation humaine |

---

## Enjeux techniques

Plusieurs problématiques ont guidé la conception du système.

- Coordination entre plusieurs agents spécialisés.
- Fiabilité des décisions prises dans un environnement génératif.
- Réduction des risques d'hallucination.
- Gestion des erreurs et des situations ambiguës.
- Protection des données et contrôle des accès.
- Intégration de l'humain dans la boucle décisionnelle.

---

## Perspectives d'amélioration

- Évaluation des performances sur un corpus documentaire plus large.
- Optimisation des coûts d'inférence des modèles.
- Renforcement de la traçabilité des actions des agents.
- Développement d'une interface utilisateur dédiée.
- Mise en place d'une supervision des interactions multi-agents.

---

## À propos du projet

Projet universitaire réalisé en équipe dans le cadre du Master 2 à Centrale Lille et à l'Université de Lille.

**Année universitaire 2026–2027**

Ce dépôt présente l'architecture, les fonctionnalités et les principaux choix techniques du projet.

Le code source du projet collectif n'est pas publié dans ce dépôt.

---

## Contact

**Kahina IKERROUYENE**  
Ingénieure IA & Data

<p>
<a href="https://www.linkedin.com/in/kahina-ikerrouyene/"><img src="https://img.shields.io/badge/LinkedIn-1E3A5F?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
&nbsp;
<a href="mailto:ikerrouyene.kahina@gmail.com"><img src="https://img.shields.io/badge/Me_contacter-1E3A5F?style=for-the-badge&logo=gmail&logoColor=white" alt="Contact"/></a>
</p>
