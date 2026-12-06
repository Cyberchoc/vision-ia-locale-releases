# vision-ia-locale-releases

Releases publiques officielles de **Vision IA Locale** — un assistant IA et des outils de bureau, 100 % local, pour Windows.

Éditeur : [Vision Digital](https://www.vision-digital.fr), Bapaume (Pas-de-Calais).

## Télécharger

Dernière version (URL stable) :

**[VisionIA.zip](https://github.com/Cyberchoc/vision-ia-locale-releases/releases/latest/download/VisionIA.zip)** — `https://github.com/Cyberchoc/vision-ia-locale-releases/releases/latest/download/VisionIA.zip`

Essai gratuit de 30 jours à partir du premier démarrage. Ensuite, une licence est nécessaire.

## Installation

1. Décompressez `VisionIA.zip` où vous voulez (clic droit, « Extraire tout… »).
2. Ouvrez le dossier `VisionIA` et lancez `VisionIA.exe`.
3. Le navigateur s'ouvre sur `http://127.0.0.1:8080` (le premier démarrage prend jusqu'à une minute). Créez votre compte, puis suivez la page « Modèles » pour installer le moteur et un modèle de discussion.

Gardez les dossiers `python` et `app` à côté de `VisionIA.exe` : l'exécutable seul ne suffit pas.

## À savoir

- Prérequis : Windows 10 ou 11, 64 bits, 16 Go de mémoire conseillés.
- Les modules Vidéo, Texte → Son, Audio → Texte et Image → 3D s'installent au premier usage (internet nécessaire, plusieurs Go) ; une carte NVIDIA est conseillée pour eux.
- Vos données sont dans `app\storage\` : sauvegardez ce dossier, ou utilisez la page Sauvegarde de l'application.

## Versions

Voir l'onglet [Releases](https://github.com/Cyberchoc/vision-ia-locale-releases/releases) pour l'historique et les notes de version.

## Vérification d'intégrité (SHA256)

Chaque release publie le hash SHA256 du fichier. Vérifier avant exécution sous PowerShell :

```powershell
Get-FileHash -Algorithm SHA256 .\VisionIA.zip
```

Le hash retourné doit correspondre exactement à celui annoncé dans les notes de la release.

## Avertissement SmartScreen

Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur » : cliquez sur « Informations complémentaires », puis « Exécuter quand même ».

## Support

contact@vision-digital.fr · https://www.vision-digital.fr/contactus
