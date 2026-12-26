# PlanSûreté : téléchargement

PlanSûreté est un logiciel Windows pour concevoir des projets de sûreté : vidéosurveillance, contrôle d'accès, intrusion et interphonie. Vous posez les appareils sur un plan, vous voyez le champ des caméras et vous préparez le dossier du projet.

Il est édité par ASFA Conseil. Page officielle : https://asfaconseil.fr/plansurete/

Ce dépôt sert seulement à télécharger l'installeur. Le code du logiciel n'est pas public.

## Version bêta

PlanSûreté est en bêta publique. Il peut contenir des erreurs. Gardez une copie de vos fichiers et vérifiez les résultats avant de les utiliser.

Sans licence, il fonctionne en démonstration :

- 25 caméras et équipements par projet ;
- 30 jours à partir de la première utilisation ;
- pas d'enregistrement des projets ;
- export en PDF seulement, avec un filigrane.

Pour demander une licence : menu `Aide > Licence…` dans le logiciel.

## Configuration

Windows 10 ou 11 en 64 bits.

## Installer

1. Ouvrez la page [Releases](https://github.com/jmic69/plansurete-telechargement/releases) et téléchargez `PlanSurete-Setup-x.y.z.exe`, où `x.y.z` est le numéro de version.
2. Contrôlez l'empreinte du fichier (voir plus bas).
3. Lancez l'installeur et suivez les écrans.

PlanSûreté n'est pas encore signé numériquement. Windows peut afficher « Windows a protégé votre ordinateur ». Si le fichier vient bien de cette page et que son empreinte est la bonne, cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ».

Si votre antivirus signale une menace, n'installez pas le logiciel et écrivez-nous.

## Contrôler l'empreinte

L'empreinte SHA-256 permet de vérifier que le fichier reçu est bien celui que nous avons publié. Ouvrez PowerShell dans le dossier du téléchargement et tapez, avec le bon numéro de version :

```powershell
Get-FileHash .\PlanSurete-Setup-x.y.z.exe -Algorithm SHA256
```

Le résultat doit être identique à l'empreinte indiquée dans la Release. Sinon, n'installez pas le fichier et écrivez-nous.

## Conditions d'utilisation

Voir [CONDITIONS.md](CONDITIONS.md).

## Contact

web@asfaconseil.fr
