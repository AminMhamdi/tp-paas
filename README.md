# TP Cloud & Virtualisation — Déployer une application sur Render

Ce dossier contient l'application Flask demandée dans le TP. Le code est prêt pour un test local et un déploiement sur Render.

## 1. Prérequis

Installer :
- Python 3.10 ou supérieur
- Git
- Visual Studio Code (facultatif)
- Un compte GitHub
- Un compte Render

Vérifier dans un terminal :

```bash
python --version
git --version
```

## 2. Lancer l'application en local (Windows)

Ouvrir un terminal dans ce dossier :

```powershell
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
py app.py
```

Ouvrir ensuite :
- http://localhost:5000
- http://localhost:5000/api/health

La première page affiche « Bonjour depuis mon premier PaaS ! » et « Version 1 ».
La route API doit retourner `{"status":"ok"}`.

Pour arrêter le serveur : `Ctrl + C`.

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

## 3. Envoyer le projet sur GitHub

1. Sur GitHub, créer un dépôt vide nommé `tp-paas` (ne pas ajouter README, licence ou .gitignore).
2. Dans le terminal, depuis ce dossier, exécuter :

```bash
git init
git add .
git commit -m "Première version"
git branch -M main
git remote add origin https://github.com/VOTRE-NOM/tp-paas.git
git push -u origin main
```

Remplacer `VOTRE-NOM` par votre identifiant GitHub. Si Git n'est pas encore configuré sur le PC :

```bash
git config --global user.name "Votre Nom"
git config --global user.email "votre-email@example.com"
```

## 4. Déployer sur Render

1. Ouvrir https://dashboard.render.com et se connecter avec GitHub.
2. Choisir **New + → Web Service**.
3. Connecter le dépôt `tp-paas`.
4. Utiliser les paramètres suivants :

| Champ Render | Valeur |
|---|---|
| Name | `tp-paas-votre-nom` (nom unique) |
| Branch | `main` |
| Root Directory | laisser vide |
| Runtime | `Python 3` |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `gunicorn app:app` |
| Instance Type | `Free` |

Choisir une région proche et vérifier qu'aucune option payante n'est sélectionnée avant de créer le service.

5. Cliquer sur **Deploy Web Service** et attendre l'état **Live**.
6. Ouvrir l'URL `https://NOM-DU-SERVICE.onrender.com`.

Render peut modifier ses offres et ses conditions. Vérifier les conditions affichées sur le tableau de bord avant de valider.

## 5. Manipulations demandées

### A — Consulter les logs
Dans Render, ouvrir **Logs**, puis visiter `/` et `/api/health`. Les lignes d'accès indiquent notamment la méthode HTTP (GET), le chemin demandé et le code HTTP retourné (par exemple 200 si la requête réussit).

### B — Modifier la variable d'environnement
Dans **Environment**, ajouter :
- Key : `MESSAGE`
- Value : `Hello depuis Render !`

Enregistrer et redéployer. Le code Python n'a pas changé : Render injecte une nouvelle valeur dans l'environnement au démarrage de l'application. La page affiche le nouveau message.

### C — Déploiement continu
Dans `app.py`, remplacer `Version 1` par `Version 2`, puis exécuter :

```bash
git add app.py
git commit -m "Passage en version 2"
git push
```

Render détecte le nouveau commit GitHub et lance automatiquement un nouveau build et un déploiement si l'auto-déploiement est activé.

### D — Erreur et retour arrière (rollback)
Pour provoquer l'erreur prévue par le TP, enlever temporairement une parenthèse dans la ligne `return jsonify(status="ok")`, puis commit et push. Le build/démarrage échoue avec une erreur de syntaxe. Corriger ensuite le code et pousser un nouveau commit, ou utiliser **Rollback** dans les événements Render si cette option est proposée.

**Intérêt du rollback :** rétablir rapidement une version connue comme fonctionnelle et réduire la durée d'indisponibilité. Le commit fautif doit néanmoins être corrigé dans le dépôt Git si l'auto-déploiement reste actif.

### E — Mise en veille
Sur l'offre gratuite décrite dans le sujet, le service peut s'endormir après une période sans requête. La première requête suivante peut être lente car l'instance doit redémarrer. Mesurer le temps réellement observé pendant votre séance : il dépend de la plateforme et ne peut pas être rempli à l'avance.

## 6. Réponses aux questions de compréhension

1. **Deux éléments gérés par le PaaS :** le système d'exploitation et l'infrastructure serveur/réseau. Il prend aussi en charge le routage HTTPS et une partie du processus de déploiement.
2. **Build command / Start command :** la build command installe les dépendances et prépare l'application ; la start command lance le processus serveur qui exécute l'application.
3. **Variables d'environnement :** elles évitent d'inscrire les mots de passe et autres secrets dans le code source, qui peut être partagé ou publié. Elles permettent aussi de changer la configuration sans modifier le code.
4. **Disque du service :** le système de fichiers d'une instance peut être éphémère ou réinitialisé lors d'un redéploiement. Les données importantes doivent être conservées dans un stockage persistant ou une base de données adaptée.
5. **Déploiement automatique :** un webhook/intégration Git entre GitHub et Render signale un nouveau push/commit sur la branche configurée.

## 7. Livrables à compléter par l'étudiant

Le ZIP ne peut pas contenir les preuves personnelles de votre compte. Ajouter au compte rendu :
- Livrable 1 : capture du Dashboard Render après connexion.
- Livrable 2 : capture de l'application locale avec l'URL `localhost` visible.
- Livrable 3 : lien réel du dépôt GitHub.
- Livrable 4 : capture de l'application déployée avec son URL publique visible.

Pour la question A, relever les lignes de logs réelles. Pour la question E, noter le temps mesuré après la période d'inactivité.

## 8. Nettoyage

À la fin du TP, supprimer le Web Service dans **Render → Settings → Delete Web Service** si vous ne souhaitez plus le conserver. Le dépôt GitHub peut être gardé.
