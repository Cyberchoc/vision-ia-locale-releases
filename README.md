# vision-ia-locale-releases

Versions publiques officielles de **Vision IA Locale** : un assistant IA et des outils de bureau pour Windows, avec des modèles d'IA qui tournent sur votre PC.

Éditeur : Vision Digital, Bapaume (Pas-de-Calais).

## Télécharger

Dernière version (adresse stable) :

**VisionIA_Installation.exe** — https://github.com/Cyberchoc/vision-ia-locale-releases/releases/latest/download/VisionIA_Installation.exe

Essai gratuit de 30 jours à partir du premier démarrage, toutes les fonctions. Ensuite, une clé de licence est nécessaire : elle se colle dans la page « Compte » de l'application.

Fiche, formules et guides : https://www.vision-digital.fr/shop/vision-ia-locale-un-assistant-ia-et-vos-outils-de-bureau-sur-votre-pc-57

## Installation

1. Lancez `VisionIA_Installation.exe` et suivez l'installation.
2. Au premier démarrage, créez votre compte, puis suivez la page « Modèles » pour installer le moteur et un modèle de discussion.

L'application se désinstalle depuis les paramètres de Windows (Applications installées), comme un logiciel classique.

## À savoir

- Windows 10 ou 11, 64 bits. Conseillé : 16 Go de mémoire et une carte graphique NVIDIA de 4 Go. Avec 4 Go, tout fonctionne sauf la vidéo ; en dessous, ni images ni vidéo. La page « Compte » indique, outil par outil, ce que votre PC peut faire.
- Les modules Vidéo, Texte → Son, Audio → Texte et Image → 3D s'installent au premier usage (internet nécessaire, plusieurs Go).
- Pour garder une copie de vos données, utilisez la page « Sauvegarde » de l'application.

## Versions

Voir l'onglet Releases pour l'historique et les notes de version.

## Vérification d'intégrité (SHA256)

Chaque version publie l'empreinte SHA256 de son fichier. Pour la vérifier sous PowerShell :

```
Get-FileHash -Algorithm SHA256 .\VisionIA_Installation.exe
```

Le résultat doit correspondre exactement à celui annoncé dans les notes de la version.

## Avertissement SmartScreen

Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur » : cliquez sur « Informations complémentaires », puis « Exécuter quand même ».

## Support

contact@vision-digital.fr · https://www.vision-digital.fr/contactus
