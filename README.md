# OraScore — téléchargement

Audit de santé des bases Oracle (12.2 à 26ai) : score sur 100, 41 contrôles,
commandes de correction prêtes à copier, alertes e-mail, Teams et Slack. En français.
Sans Diagnostics Pack déclaré, aucune vue AWR/ASH n'est interrogée.

## Télécharger

Dernière version : [OraScore_Pro_v1.2.0_Portable.zip](https://github.com/orascore-io/telechargement/releases/latest/download/OraScore_Pro_v1.2.0_Portable.zip)

L'empreinte SHA-256 du ZIP figure dans les notes de chaque version.

## Essai gratuit, sans formulaire

30 jours, 7 bases au plus : dans l'assistant, cochez « Version d'évaluation ».
À la fin de l'essai, rien n'est bloqué : les analyses continuent en mode réduit
(Lite : 10 contrôles sur 41).

## Installer

- **Windows** : clic droit sur le ZIP → Propriétés → cochez « Débloquer » → OK, puis décompressez et double-cliquez sur `1_DEMARRER_OraScore.bat` (sans cela, le Contrôle intelligent des applications de Windows 11 bloque le lanceur).
- **Linux** (Oracle Linux / RHEL 7, 8, 9) : `unzip`, puis `./linux/install_linux.sh`.

Python est inclus : ni droits administrateur, ni Oracle Client, ni accès internet.

## Licence et support

- Site : https://www.orascore.io
- Demander une licence : https://www.orascore.io/licence
- Support : support@orascore.io

Logiciel propriétaire, code source non publié. Conditions : `LICENSE.txt` dans le ZIP.
OraScore est un outil indépendant, non affilié à Oracle Corporation.
