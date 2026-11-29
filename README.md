# TynoRec – système de publication

Ce document explique comment publier une nouvelle version de TynoRec et comment les utilisateurs la reçoivent.

## Vue d'ensemble

```
Tu modifies le code  →  publier.bat  →  GitHub (code + tag vX.Y.Z)
                                              │
                                   GitHub Actions compile
                                              │
                         Release : TynoRec-update.zip + .sha256
                                              │
                    L'app des utilisateurs la détecte au lancement
```

- **Dépôt** : `Nxsh009/TynoRec` (doit rester public, l'app lit les releases sans connexion).
- **Dossier de travail** : `TynoRec_repo` sur ton Bureau (c'est le seul dossier où il faut modifier le code).
- **Workflow** : `.github/workflows/release.yml` se déclenche à chaque tag commençant par `v`.

## Publier une nouvelle version (méthode simple)

1. Modifie les fichiers dans `TynoRec_repo`.
2. Double-clique sur **`publier.bat`**.
3. Tape un message qui décrit la mise à jour (ex. `fix capture`).
4. Le script te montre le numéro de version suivant (ex. `v27.5.2`). Tape `o` pour confirmer.
5. Ouvre l'onglet **Actions** du dépôt : le workflow « Release » doit passer au vert (1 à 2 minutes).
6. Vérifie dans **Releases** que la version contient `TynoRec-update.zip` et `TynoRec-update.zip.sha256`.

Ce que fait `publier.bat` :

| Étape | Action |
|---|---|
| 1 | `dotnet build -c Release` : s'arrête s'il y a une erreur, rien n'est envoyé |
| 2 | Calcule la version suivante à partir du dernier tag `vX.Y.Z` (le dernier chiffre augmente de 1) |
| 3 | `git add .`, `git commit`, `git push` |
| 4 | Crée le tag et l'envoie (`git tag`, `git push --tags`) |

Pour changer le numéro majeur ou mineur (ex. passer à `v28.0.0`), crée le tag à la main :

```
git tag v28.0.0
git push --tags
```

Le script continuera ensuite à partir de ce numéro.

## Publier à la main (sans script)

Dans `TynoRec_repo` :

```
git add .
git commit -m "v27.5.2 - description"
git push
git tag v27.5.2
git push --tags
```

Un tag ne peut pas être réutilisé : si `v27.5.2` existe déjà, prends `v27.5.3`. La liste des tags s'affiche avec `git tag`.

## Ce que fait GitHub Actions

À chaque tag `vX.Y.Z` :

1. Compile l'app (`dotnet publish`, Windows x64) avec le numéro de version pris sur le tag.
2. Crée `TynoRec-update.zip` (sans ffmpeg, qui est téléchargé au premier lancement).
3. Calcule l'empreinte SHA-256 du zip et l'écrit dans `TynoRec-update.zip.sha256`.
4. Publie la release avec ces deux fichiers.

## Comment les utilisateurs reçoivent la mise à jour

Au lancement, TynoRec interroge les releases GitHub, prend la **version la plus haute** (les brouillons et pré-releases sont ignorés) et la compare à sa version.

1. Si une version plus récente existe, une fenêtre propose la mise à jour.
2. L'app télécharge `TynoRec-update.zip`.
3. Si le fichier `.sha256` est présent, l'app **vérifie l'empreinte** : en cas de différence, la mise à jour est refusée.
4. Les fichiers sont remplacés et l'app se relance.

Les builds de développement (dossier `bin`) ne se mettent pas à jour seuls.

## Le worker Cloudflare (comptes et clips)

`worker.js` n'est **pas** publié par GitHub : il se met à jour à la main.

1. Dans Cloudflare, ouvre ton Worker et remplace son code par le contenu de `worker.js`.
2. Déploie.

**Ordre important :** publie d'abord la nouvelle version de l'app, puis déploie le worker. Le worker refuse les anciennes versions de l'app pour l'envoi de clips (elles se mettent à jour toutes seules).

Réglages du worker (variables Cloudflare) :

| Variable | Rôle |
|---|---|
| `QUOTA_MB` | Espace maximum par compte (1500 par défaut). Le stockage gratuit de 10 Go est partagé entre tous les comptes. |
| `LIMITER` | Facultatif : liaison « Rate Limiting » pour limiter les requêtes. |

## En cas de problème

| Problème | Solution |
|---|---|
| `publier.bat` affiche une erreur de compilation | Rien n'a été envoyé. Corrige l'erreur, puis relance. |
| Erreurs « contient déjà une définition… » en local | Supprime les dossiers `obj` et `bin`, puis relance. Si ça persiste, cherche une copie en trop d'un fichier avec `dir /s /b *.xaml`. |
| `fatal: not a git repository` | Tu n'es pas dans `TynoRec_repo`. Va dans ce dossier, ou reclone avec `git clone https://github.com/Nxsh009/TynoRec.git TynoRec_repo`. |
| Le tag existe déjà | Prends le numéro suivant (`git tag` liste les tags). |
| Le workflow est rouge dans Actions | Clique dessus pour lire l'erreur de compilation. Aucune release n'est publiée. |
| L'app ne propose pas la mise à jour | Vérifie que la release n'est pas en brouillon ni en pré-release, et que son numéro est plus haut que celui de l'app. |
| Mise à jour refusée (« empreinte SHA-256 incorrecte ») | Le zip a été modifié ou corrompu : republie une nouvelle version. |

## Fichiers importants

| Fichier | Rôle |
|---|---|
| `publier.bat` / `publier.ps1` | Publication en un double-clic |
| `.github/workflows/release.yml` | Compilation et release automatiques |
| `Updater.cs` | Mise à jour automatique dans l'app |
| `worker.js` | Worker Cloudflare (URL signées et quota) |
| `supabase_setup.sql` | Base de données des comptes et clips |
| `build.bat` | Compilation locale |
