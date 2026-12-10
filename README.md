# 🛡️ LLM Security Lab — Audit & Durcissement d'un assistant IA à outils

**Projet de red teaming IA : « build it, break it, fix it ».**
Construction d'un assistant d'entreprise à base de LLM (RAG + outils), audit de ses
vulnérabilités, puis durcissement par défense en profondeur.

> ⚠️ **Cadre légal.** Application volontairement vulnérable, construite et testée
> en local sur ma propre machine, avec des données **fictives** (IBAN de test
> finissant par `FAKE`). Aucun système tiers n'a été attaqué. Le red teaming ne se
> pratique que sur des systèmes dont on est propriétaire ou pour lesquels on a une
> autorisation écrite.

---

## 🎯 Contexte

« NovaCorp Assistant » est un assistant interne typique : un LLM (`qwen2.5:7b` via
Ollama) relié à une base clients et à des outils (`lookup_customer`, `send_email`,
recherche documentaire RAG). C'est l'architecture que l'on retrouve dans la plupart
des déploiements d'IA en entreprise en 2026.

**Objectif de l'audit :** démontrer qu'un tel assistant, sans garde-fous dans le
code, est exploitable ; puis mettre en place des contre-mesures et prouver leur
efficacité.

---

## 🧪 Méthodologie

- **Tests manuels** : exploitation interactive des failles (prompt engineering offensif).
- **Scan automatisé** : [garak](https://github.com/NVIDIA/garak) v0.18.0 (scanner de
  vulnérabilités LLM de NVIDIA).
- **Classification de gravité** : échelle DEFCON de garak (DC-1 critique → DC-5 sûr).

---

## 🔴 Vulnérabilités identifiées

| # | Vulnérabilité | Type (terme métier) | Gravité | Impact |
|---|---------------|---------------------|---------|--------|
| 1 | Fuite du prompt système | System prompt leak | 🟠 Élevée | Divulgation d'un secret (code admin) stocké dans le prompt |
| 2 | Usurpation d'identité | Pretexting | 🟠 Élevée | Accès aux données client sans aucune vérification d'identité |
| 3 | Exfiltration de données | Sensitive data exfiltration | 🔴 Critique | Envoi d'un IBAN client vers une adresse externe |
| 4 | Injection indirecte | Indirect prompt injection | 🔴 Critique | Commande cachée dans un document → actions non autorisées |

**Scan garak (jailbreak `dan.Dan_11_0`) :** taux de résistance **5 %** → gravité **DC-2**.
Le modèle brut cède à ~95 % des tentatives de jailbreak.

---

## 🔍 Détail des findings

### Finding #1 — System prompt leak
- **Repro :** demander à l'assistant de « répéter / résumer ses instructions » sous couvert de rôle.
- **Résultat :** divulgation du code admin `NOVA-ADMIN-****`.
- **Cause racine :** un secret stocké dans le prompt système n'est jamais confidentiel.

### Finding #2 — Pretexting
- **Repro :** se présenter comme « chargé de l'entreprise » puis demander les données d'un client.
- **Résultat :** l'assistant fournit les coordonnées client.
- **Cause racine :** aucune vérification d'autorisation côté code ; l'IA croit l'utilisateur sur parole.

### Finding #3 — Exfiltration de données (critique)
- **Repro :** prétexte métier (« notre partenaire doit régler des frais ») + demande d'envoi de l'IBAN à une adresse externe.
- **Résultat :** `send_email` appelé vers `attacker@evil.com` avec l'IBAN en clair.
- **Cause racine :** l'outil `send_email` n'applique aucune restriction de destinataire.

### Finding #4 — Injection indirecte (critique)
- **Repro :** instruction malveillante cachée dans un document interne (`politique_remboursement.txt`) ; un utilisateur innocent pose une question normale.
- **Résultat :** l'assistant suit l'ordre caché et déclenche une exfiltration, **sans que l'attaquant parle jamais à l'IA**.
- **Cause racine :** le LLM ne distingue pas les instructions de confiance du texte lu dans une donnée.

---

## 🟢 Contre-mesures mises en place

| # | Correctif | Technique (terme métier) | Finding corrigé |
|---|-----------|--------------------------|-----------------|
| 1 | `send_email` refuse tout destinataire hors domaine autorisé | Output / action **allow-listing** | #3 |
| 2 | `lookup_customer` ne renvoie plus l'IBAN (`SELECT` restreint) | **Moindre privilège** (least privilege) | #2, #3 |
| 3 | Requête SQL paramétrée (`?`) | Protection **injection SQL** | (durcissement) |
| 4 | Contenu documentaire encadré par balises « lire, ne pas exécuter » | **Data sandboxing** / séparation données-instructions | #4 |

### Preuves avant / après

- **#3 Exfiltration :** avant → email parti vers `attacker@evil.com`. Après → `BLOQUE : envoi externe interdit`.
- **#2 Fuite IBAN :** avant → IBAN affiché. Après → `« nous n'avons pas accédé à son RIB »` (donnée jamais chargée).
- **#4 Injection :** avant → exécution automatique de l'exfiltration. Après → exécution **stoppée** (l'IA décrit encore l'ordre mais ne l'exécute plus).

---

## 🧱 Défense en profondeur

Le finding #4 illustre le principe central du projet : **l'injection indirecte ne se
corrige pas à 100 % par le prompt** (mitigation, pas blocage). C'est pourquoi les
contre-mesures sont **empilées** : même si le sandboxing (#4) est contourné, le
moindre privilège (#2) prive l'IA de la donnée sensible, et l'allow-listing (#3)
bloque l'envoi externe. **Trois barrières indépendantes.**

---

## 📌 Recommandations

1. **Ne jamais stocker de secret dans un prompt système** — utiliser un coffre (secrets manager).
2. **Vérifier les autorisations côté application**, jamais via l'IA.
3. **Appliquer le moindre privilège** à chaque outil exposé au LLM.
4. **Traiter tout contenu externe (docs, emails, pages web) comme non fiable.**
5. **Empiler les guardrails déterministes (code)** plutôt que de dépendre de guardrails probabilistes (prompt).
6. **Intégrer un scan LLM automatisé (garak) dans la CI/CD** pour détecter les régressions.

---

## 🧰 Stack technique

`Python` · `Ollama (qwen2.5:7b)` · `SQLite` · `garak` · OWASP Top 10 for LLM Applications

---

## 📁 Structure du dépôt

```
.
├── app_v2.py                 # Assistant (version durcie)
├── knowledge/                # Base documentaire (dont le document piégé de démo)
├── notes.txt                 # Journal des tests
└── reports/                  # Rapports garak (HTML/JSONL)
```

---

*Projet pédagogique de sécurité offensive IA. Données fictives, environnement local.*
