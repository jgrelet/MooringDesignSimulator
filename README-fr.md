# Mooring Design Simulator

[![CI](https://github.com/jgrelet/Mooring-simulator-v2/actions/workflows/ci.yml/badge.svg)](https://github.com/jgrelet/Mooring-simulator-v2/actions/workflows/ci.yml)
[![Release](https://github.com/jgrelet/Mooring-simulator-v2/actions/workflows/release.yml/badge.svg)](https://github.com/jgrelet/Mooring-simulator-v2/actions/workflows/release.yml)
[![CI](https://github.com/jgrelet/MDS-rs/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/jgrelet/MDS-rs/actions/workflows/ci.yml)
[![Release](https://github.com/jgrelet/MDS-rs/actions/workflows/release.yml/badge.svg)](https://github.com/jgrelet/MDS-rs/actions/workflows/release.yml)

[English version](README.md).

**Concevoir, simuler et préparer des mouillages océanographiques de subsurface.**

MooringDesignSimulator (ou MDS) est une application de bureau qui combine un outil de conception graphique, une bibliothèque de composants et des calculs d’allongement des mouillages océanographiques de subsurface. Elle permet aux utilisateurs de comparer différentes configurations en fonction de divers profils de courant et de préparer les rapports et documents de préparation nécessaires à leur conception et mise en œuvre en mer.

MooringDesignSimulator a été développé dans le cadre d’un projet mené par Arnaud Le Fur, alors étudiant en stage d'ingénieur, effectué en 2014 au laboratoire du LOPS de l’Ifremer, intitulé « Développement et validation d’un logiciel de simulation de ligne de mouillage ». L’objectif était de remplacer deux programmes MATLAB utilisés par la communauté océanographique : Runmoor et Mooring Design and Dynamics (MDD). La version originale, développée en Python 2 et Qt4, n’étant plus maintenable et présentant certaines limites, j’ai décidé de réécrire entièrement le logiciel en utilisant Python 3.14 et PySide6, tout en conservant les principes de l’interface utilisateur et en y ajoutant de nouvelles fonctionnalités.

## Nouveautés

MDS inclut désormais un moteur numérique (solveur) Rust optionnel construit à partir de `mds-core`, le crate du solveur commun destiné aux applications Python et Rust. Dans l’application Python, l’activer dans **Global configuration** en sélectionnant le moteur **Rust** ; Python reste le choix par défaut. **Help > About** identifie le moteur sélectionné et sa construction native.

La release candidate **2.1.0-RC24** est disponible pour **Windows amd64 sur Preview**, via le service Google Drive MDS. Elle apporte un résumé de simulation Standard compact, un mode Advanced commun aux scénarios de courant, des résumés PDF complémentaires sans doublons et la correction des composantes des efforts au lest avec le moteur Rust. Les téléchargements GitHub restent en **RC23** pour Windows amd64 et Linux amd64/arm64 ; les paquets RC24 sur GitHub et Linux sont reportés à janvier. **Stable** reçoit les versions finales GitHub.

[Télécharger depuis GitHub](https://github.com/jgrelet/MooringDesignSimulator/releases/tag/v2.1.0-RC23) · [Dossier Google Drive](https://drive.google.com/drive/folders/1sHDrq_eoT6s5SJP03hzDAy8EkFaeUe5Z?usp=sharing) · [Documentation française](https://github.com/jgrelet/MooringDesignSimulator/wiki/Home-fr) · [English documentation](https://github.com/jgrelet/MooringDesignSimulator/wiki/Home) · [Historique des versions](CHANGELOG.md)

## Fonctionnalités

- Choisir le moteur numérique Rust expérimental inclus dans la configuration globale pour les simulations, rapports et préparation des câbles ; Python reste le choix par défaut. Help > About identifie le moteur sélectionné et sa construction native.
- Adopter les longueurs de câbles et positions de clamps préparées comme conception modifiable, conserver les objectifs scientifiques et recalculer les scénarios de courant de façon cohérente ; identifier l’origine des résultats et retrouver la préparation dans les rapports PDF et Deployment Sheets.
- Concevoir plusieurs mouillages dans des onglets indépendants ; dupliquer un mouillage ou copier des groupes de composants avec leurs instruments clampés.
- Définir les positions imposées, verrouiller les longueurs standards préparées et adapter la ligne à la bathymétrie.
- Gérer une bibliothèque de flotteurs, instruments, câbles, cordages, largueurs, terminaux et lests.
- Définir les profils de courant par saisie ou import de fichiers au format CSV, TXT ou NetCDF.
- Comparer les profondeurs, tensions, allongements, poids de lest et indicateurs de déploiement/récupération dans les tableaux et graphes.
- Générer des rapports PDF et des fiches de préparation A3 avec marquages des cordages et numéros de série des instruments.
- Importer et exporter les projets au format historique Mooring Simulator V1, avec contrôles de compatibilité.

![Vue de conception RC13](https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/mooring-designer-rc13.png)

<p align="center"><em>RC13 — Conception sur deux colonnes, librairie d’instruments, éditeur de composants et onglets de simulation.</em></p>

![Résultats de simulation](https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/mooring-simulation-results-rc8.png)

<p align="center"><em>Résultats de la simulation en statique ou avec courant.</em></p>

## Démarrer

1. Télécharger puis extraire entièrement le paquet adapté : [Windows amd64](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC23/mooringDesignSimulator-windows-amd64.zip), [Linux amd64](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC23/mooringDesignSimulator-linux-amd64.tar.gz) ou [Linux arm64](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC23/mooringDesignSimulator-linux-arm64.tar.gz). Les paquets macOS ne sont pas inclus.
2. Conserver l’application avec les dossiers `library/` et `examples/` fournis.
3. Ouvrir un exemple, adapter sa conception et lancer la simulation.

Pour une installation Windows existante, télécharger [mooringDesignSimulator.exe](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC23/mooringDesignSimulator.exe) et remplacer l’exécutable dans le dossier installé, en conservant sa librairie et ses ressources. Vérifier les téléchargements avec [SHA256SUMS-2.1.0-RC23.txt](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC23/SHA256SUMS-2.1.0-RC23.txt).

**Mise à jour sous Windows :** si une installation précédente contient déjà les dossiers `library/` et `examples/`, il suffit de télécharger `mooringDesignSimulator.exe` et de remplacer l’exécutable existant dans ce dossier d’installation. Télécharger l’archive complète pour obtenir également les dernières versions de la bibliothèque et des exemples fournis.

La documentation se trouve dans le [wiki du projet](https://github.com/jgrelet/MooringDesignSimulator/wiki/Home-fr). Consulter [Installation et premier lancement](https://github.com/jgrelet/MooringDesignSimulator/wiki/Installation-fr), puis le [guide d’utilisation](https://github.com/jgrelet/MooringDesignSimulator/wiki/UseApplication-fr). L’application utilise un solveur statique et des modèles simplifiés de lancement et de récupération ; elle ne réalise pas une simulation dynamique complète.

Le code source est maintenu dans un dépôt privé. Ce dépôt public présente le logiciel ; sa documentation est maintenue dans le wiki.

**Auteur : J. Grelet.**
