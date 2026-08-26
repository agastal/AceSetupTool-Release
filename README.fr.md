# ACE Setup Tool

[English](README.md) | [Italiano](README.it.md) | [Español](README.es.md) | **Français** | [Deutsch](README.de.md)

ACE Setup Tool est une application de bureau Windows permettant de gérer, comparer et
analyser les setups des véhicules dans **Assetto Corsa EVO**. Elle lit et écrit les
fichiers `.carsetup`, importe la télémétrie MoTeC et fournit des diagnostics de
performance.

> Dépôt officiel de distribution binaire. Le code source n'est pas distribué.

## Téléchargement

Téléchargez l'installateur, la version portable et les sommes de contrôle depuis la
page [Releases](https://github.com/agastal/AceSetupTool-Release/releases).

- `AceSetupTool-<version>-setup.exe` — installateur recommandé ;
- `AceSetupTool-<version>-portable.zip` — version sans installation ;
- `AceSetupTool-<version>-setup-net.exe` — installateur plus léger pour les ordinateurs
  disposant déjà de .NET 10 ;
- `AceSetupTool-<version>-portable-net.zip` — la même version sans installation ;
- `SHA256SUMS.txt` — empreintes SHA-256 des fichiers publiés.

GitHub Releases est l'unique canal officiel de distribution. Ne téléchargez pas
d'exécutables depuis des miroirs ou des liens tiers.

## Fonctionnalités

- lecture, modification et sauvegarde des fichiers `.carsetup` ;
- comparaison de setups et exportation CSV ;
- exportation des valeurs actuelles du setup dans un PDF paginé ;
- importation de la télémétrie MoTeC dans une archive locale ;
- importation des résultats EVO et consultation des classements complets par voiture et circuit ;
- tableau de bord Live avec données de pilotage en temps réel et conseils localisés depuis la mémoire partagée d'ACE ;
- comparaison animée d'un tour archivé avec un fichier MoTeC `.ld` externe ;
- diagnostic des pressions et températures des pneus, des suspensions, du carrossage et
  de la hauteur de caisse ;
- affichage de graphiques et de cartes du circuit ;
- interface en italien, anglais, espagnol, français et allemand ;
- thème clair/sombre automatique selon Windows.

## Configuration requise

- Windows 10/11 x64 ;
- Assetto Corsa EVO ;
- aucun runtime séparé : .NET et Windows App SDK sont inclus.

L'installation s'effectue pour l'utilisateur courant et ne requiert aucun privilège
d'administrateur. L'archive portable doit être extraite intégralement : ne copiez pas
uniquement l'exécutable.

Les fichiers `-net` contiennent le même programme sans le runtime .NET intégré : 158 Mo
installés au lieu de 235, et ils nécessitent
[.NET 10 (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) sur l'ordinateur.
Windows App SDK y est également inclus : .NET est donc le seul prérequis. L'installateur
`-net` le vérifie et s'arrête avec un message plutôt que d'installer un programme qui
ne démarrerait pas. En cas de doute, choisissez la version standard.

Pour vérifier la présence de .NET 10, ouvrez un terminal et exécutez
`dotnet --list-runtimes` : si une ligne `Microsoft.NETCore.App 10.x` apparaît, les
fichiers `-net` fonctionneront. Sinon, ou si la commande est introuvable, utilisez la
version standard. Windows n'inclut pas .NET 10 : .NET Framework, préinstallé, est une
plateforme différente.

## Approuvé par Red Kongs

<p align="left">
  &nbsp;&nbsp;<img src="media/red-kongs.png" alt="Red Kongs Racing Team" width="245" hspace="16" vspace="6"/>
</p>

ACE Setup Tool est un outil **approuvé par Red Kongs**.

## Aperçu

### Tableau de bord Live

<p align="center">
  <img src="media/10-live-fr.png" alt="Tableau de bord Live avec données de pilotage et conseils en temps réel" width="70%"/>
</p>

Le tableau de bord Live lit la mémoire partagée d'ACE et réunit dans une vue adaptative
la vitesse, le rapport, le régime, le carburant, les pédales, les temps au tour et par
secteur, le delta, la position, l'état des pneus et de l'électronique ainsi que la
session. Les conseils localisés emploient des icônes colorées et la taille du texte est réglable.
### Setup et paramètres des pneus

<p align="center">
  <img src="media/01-setup-gomme.png" alt="Éditeur du setup et des paramètres des pneus" width="70%"/>
</p>

Sélectionnez une voiture, un circuit et un setup enregistré, puis modifiez la pression,
le carrossage et le pincement de chaque roue en unités réelles. L'en-tête affiche aussi
le meilleur tour, la médiane et le nombre de tours utiles ; la barre d'outils permet
d'enregistrer, recharger et importer ou exporter les données au format CSV.

### Comparaison côte à côte des setups

<p align="center">
  <img src="media/04-confronto.png" alt="Comparaison côte à côte de deux setups" width="70%"/>
</p>

Choisissez deux configurations et examinez leurs paramètres dans un même tableau, avec
les unités, les deux valeurs et les écarts mis en évidence. Un filtre limite la liste
aux différences, le pied de page indique le nombre de paramètres modifiés par rapport
au total, et le résultat peut être exporté en CSV.

### Synthèse des performances par setup

<p align="center">
  <img src="media/06-risultati-segnalazioni.png" alt="Mesures de performance regroupées par setup" width="70%"/>
</p>

Consultez pour chaque setup le meilleur tour, la médiane, le nombre de tours, la
pression à chaud des quatre pneus et la part du tour passée sur les butées. Cette vue
consolidée facilite la comparaison du rythme, de la régularité et des principaux
indicateurs des pneus et des suspensions.

### Traces d'accélérateur, de frein et de direction

<p align="center">
  <img src="media/07-risultati-grafici.png" alt="Traces d'accélérateur, de frein et de direction sur la distance du tour" width="70%"/>
</p>

Affichez les pourcentages d'accélérateur et de frein ainsi que l'angle de direction sur
la distance du tour. Les sélecteurs de tour et de référence facilitent l'analyse des
points de freinage, de la remise des gaz et des corrections de direction au même
endroit du circuit.

### Comparaison télémétrique animée

<p align="center">
  <img src="media/09-risultati-telemetria.png" alt="Comparaison animée d'un tour archivé et d'une télémétrie MoTeC externe" width="70%"/>
</p>

Superposez un tour enregistré pour le setup sélectionné à un enregistrement MoTeC `.ld`
externe. La lecture synchronise les marqueurs des deux voitures, la vitesse,
l'accélérateur et le frein ; les commandes de zoom, de déplacement et d'ajustement
facilitent l'étude des trajectoires et des actions du pilote.

### Préparation de course et calcul de stratégie

<p align="center">
  <img src="media/08-preparazione.png" alt="Calculateur de préparation de course et de stratégie" width="70%"/>
</p>

Saisissez la durée de la course et des qualifications, les arrêts prévus, le temps perdu
dans la voie des stands, la capacité du réservoir et la marge de carburant. Le calcul
utilise la voiture et le circuit sélectionnés pour produire une synthèse de stratégie
fondée sur le setup choisi et son temps médian.

## Données et confidentialité

Les paramètres et l'archive de télémétrie sont stockés localement :

| Donnée | Emplacement |
|---|---|
| Paramètres | `%APPDATA%\AceSetupTool\` |
| Archive de télémétrie | `%LOCALAPPDATA%\AceSetupTool\` |

ACE Setup Tool n'implémente aucune télémétrie utilisateur et ne transmet à distance ni
setups ni données de conduite. Les interactions avec GitHub pour les téléchargements,
les Issues ou d'autres fonctions du site sont externes à l'application et soumises aux
conditions de GitHub. Ne publiez pas dans une Issue de journaux, setups ou données de
télémétrie que vous souhaitez garder privés.

## Licence

ACE Setup Tool est un **freeware propriétaire**, distribué uniquement sous forme
binaire. Il peut être utilisé gratuitement conformément à la
[licence française](LICENSE.fr.txt) et à l'[EULA française](EULA.fr.txt). Le texte
anglais de la [licence](LICENSE.txt) et de l'[EULA](EULA.en.txt) prévaut dans la mesure
permise par la législation applicable. Des traductions de courtoisie sont également
disponibles en [italien](LICENSE.it.txt), [espagnol](LICENSE.es.txt) et
[allemand](LICENSE.de.txt), avec les EULA correspondantes en
[italien](EULA.it.txt), [espagnol](EULA.es.txt) et [allemand](EULA.de.txt).

Les licences et attributions des composants inclus figurent dans
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) et le répertoire
[`third-party`](third-party/). Les textes des licences tierces restent dans leur langue
d'origine.

## Assistance

Pour signaler un problème, utilisez les
[Issues](https://github.com/agastal/AceSetupTool-Release/issues) et indiquez la version de
l'application, la version de Windows et les étapes permettant de le reproduire.

## Marques et affiliation

ACE Setup Tool est un projet indépendant et non officiel. Il n'est ni affilié à, ni
approuvé, ni pris en charge par Kunos Simulazioni ou par l'éditeur d'Assetto Corsa EVO.
Les noms de produits et les marques appartiennent à leurs propriétaires respectifs.

Copyright © 2026 Adriano Gastaldello. Tous droits réservés.
