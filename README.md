# tonclaude

Espace de travail partagé pour la campagne de growth hacking **tonclaude**, menée par Fred (GenieFactory) et Tristan ThéoTiste.

Ce repo est **autonome et isolé** : il ne contient rien de GF Brain et ne donne accès à rien d'autre que cette campagne. C'est le seul dossier partagé entre les deux partenaires.

## Principe

On travaille comme en Cowork à deux : un dossier local commun, synchronisé via Git. Chacun branche son Cowork sur sa copie locale du dossier, pull avant de bosser, push après. Git gère l'historique et la fusion.

## Structure

```
tonclaude/
├── README.md          ← ce fichier
├── tonclaude-plan.md  ← PLAN MAÎTRE de la campagne (doc de référence)
├── CONTEXTE.md        ← contexte projet : qui, quoi, objectif
├── CLAUDE.md          ← instructions pour Cowork sur ce repo
├── campagne/
│   ├── backlog.md     ← backlog de tactiques / idées à trier
│   └── journal.md     ← log des actions et résultats
└── assets/            ← créas, copies, visuels
```

## Onboarding (à faire une fois)

### 1. Installer Cowork
Installer l'app Claude desktop et activer Cowork mode.

### 2. Récupérer le dossier
Cloner le repo en local (Fred fournit l'URL une fois le repo poussé sur GitHub) :

```
git clone <url-du-repo> tonclaude
cd tonclaude
```

### 3. Brancher Cowork
Dans Cowork, sélectionner le dossier `tonclaude` cloné comme dossier de travail.

## Workflow quotidien

Avant de commencer :
```
git pull
```

Après une session de travail :
```
git add -A
git commit -m "ce que tu as fait"
git push
```

Règle simple : on pull en début de session, on push en fin de session, on écrit des messages de commit clairs. Une seule branche `main`, le repo est petit.

## Règle d'or

Rien de confidentiel GF ici. Ce repo peut être partagé avec un partenaire externe. Pas de secrets, pas de tokens, pas de données clients GF (voir `.gitignore`).
