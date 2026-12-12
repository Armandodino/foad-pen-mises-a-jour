# Foad Pen : mises à jour

Ce dépôt public contient uniquement l'installateur de **Foad Pen** et son manifeste de mise à jour.
Foad Pen est l'outil d'annotation et de tableau blanc des cours en ligne de la FOAD de l'Université Jean Lorougnon Guédé (UJLoG).

## Installer

Téléchargez la dernière version avec ce lien, sur n'importe quel ordinateur Windows :

**https://github.com/Armandodino/foad-pen-mises-a-jour/raw/main/FoadPen_Setup.exe**

Puis lancez le fichier. L'installation se fait sans droits administrateur.

## Mises à jour automatiques

Chaque poste où Foad Pen est installé consulte `version.txt`. Quand une nouvelle version y est publiée, la barre d'outils propose la mise à jour : un toucher télécharge l'installateur, vérifie son empreinte SHA-256 et l'installe par-dessus l'ancienne version, sans perdre les cours ni les réglages.

Ce dépôt est alimenté automatiquement à chaque nouvelle version. Ne le passez pas en privé : les postes ne pourraient plus recevoir les mises à jour.

Conception et développement : Armando ANZAN
© 2026 Armando ANZAN. Logiciel libre sous licence MIT, conçu pour la FOAD de l'Université Jean Lorougnon Guédé (UJLoG).
Code source : https://github.com/Armandodino/foad-pen
