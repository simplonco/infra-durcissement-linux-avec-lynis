---
title: "Durcissement Linux avec Lynis"
description: "Auditer et durcir un serveur Linux avec Lynis : installation, premier audit, lecture du rapport et du score, remédiation"
show_toc: true
---

## 📝 Introduction

Dans cette ressource, tu vas apprendre à sécuriser ton serveur Linux en utilisant les bonnes pratiques de sécurité et l'outil Lynis.

## 🎯 Objectifs

À la fin de cette ressource, tu seras capable de :

- ✅ Suivre les bonnes pratiques de sécurité pour sécuriser ton serveur Linux
- ✅ Utiliser l'outil Lynis pour auditer la sécurité de ton serveur

## 🔏 Lynis

Lynis est un petit utilitaire en ligne de commande open source spécialisé dans le durcissement Linux, macOS ou tout système basé sur Unix. Il permet d'analyser la configuration de ton serveur ou ton desktop, et te faire des recommandations pour améliorer sa sécurité.

La société [CISOFY](https://cisofy.com/), qui développe l'outil, propose aussi des versions Lynis Enterprise, en mode SaaS ou auto-hébergé.  
[https://cisofy.com/pricing/](https://cisofy.com/pricing/)

Lynis est utilisé pour réaliser des :

- Audit de sécurité
- Tests de conformité (par exemple PCI, HIPAA, SOx)
- Tests de pénétration
- Détection de vulnérabilité
- Durcissement du système

Un de ses points forts est qu'il est capable de détecter des services qui tournent sur ta machine, pour les analyser.  
Par exemple, si ton serveur est un serveur Apache, Lynis est capable de le déceler et d'effectuer des tests Apache spécifiques.  
En gros, il va charger les plugins qui correspondent à ce qu'il a trouvé sur le système (sur une machine Debian, il utilisera le plugin Debian, c'est logique 😜)

Un autre point fort est qu'il permet d'auditer un système sur différentes couches (défense en profondeur), comme indiqué dans la ressource ci-dessous qui porte sur les principes de durcissement système :

[Principes de durcissement système](https://simplonco.github.io/infra-principes-de-durcissement-systeme/)

Lors d'un audit, il va effectuer les étapes suivantes :

1. Initialisation
2. Vérifications de base, telles que la propriété du fichier
3. Détermine le système d'exploitation et les outils
4. Recherche des composants logiciels disponibles
5. Vérifie la dernière version de Lynis
6. Exécute les plugins activés
7. Exécute des tests de sécurité par catégorie
8. Effectue l'exécution de tests personnalisés (facultatif)
9. Rapport sur l'état de l'analyse de sécurité

Tu peux utiliser Lynis pour durcir tes machines avant d'installer tes services. En intégrant la sécurité dès le début du cycle de vie de tes services, tu t'assures que chaque système respecte les normes et bonnes pratiques de sécurité dès sa création.

Lynis peut aussi être utilisé pour durcir tes systèmes après coup, une fois que tes services sont installés, en analysant les configurations existantes et en identifiant les améliorations possibles.

En gros, Lynis est utile avant et après le déploiement, sans restrictions.

Il n'est pas intrusif : il n'apporte aucune modification à tes configurations, mais te propose des ajustements. Tu as le choix d'implémenter ou non ces propositions en fonction de ton contexte.

Lynis utilise plusieurs normes et référentiels pour effectuer ses tests :

* Les guides et recommandations des fournisseurs (Debian, Red Hat, etc.)
* Les [Benchmarks du CIS](https://www.cisecurity.org/cis-benchmarks)
* Les [référentiels du NIST](https://ncp.nist.gov/repository)
* Les données [OpenScap](https://www.open-scap.org/)

## 🔍 Audit

### Installation de Lynis

**Réfère-toi à la documentation officielle pour les possibilités d'installation :**

[https://cisofy.com/lynis/#installation](https://cisofy.com/lynis/#installation)
{:.alert-info}

Sous Debian et Ubuntu, tu peux installer Lynis en utilisant le gestionnaire de paquets APT :

```bash
sudo apt update
sudo apt install lynis -y
```

En utilisant cette solution, tu n'auras pas forcément la dernière version de Lynis.  
D'ailleurs, sur une distribution **Debian 12 Bookworm**, la version présente dans les dépôts de la distribution à ce jour est la 3.0.8, et est obsolète.

Pour vérifier ta version de Lynis, tu peux utiliser les commandes suivantes (en `root`) :

```bash
root@debian:~# lynis update check
status=outdated

root@debian:~# lynis update info
 == Lynis ==
  Version            : 3.0.8
  Status             : Outdated
  Installed version  : 308
  Latest version     : 311
  Release date       : 2022-05-17
  Project page       : https://cisofy.com/lynis/
  Source code        : https://github.com/CISOfy/lynis
  Latest package     : https://packages.cisofy.com/
2007-2021, CISOfy - https://cisofy.com/lynis/
```

Comme Lynis te permet de vérifier les vulnérabilités sur ton système, il est préférable d'avoir la dernière version de l'outil, qui embarquera les derniers référentiels.

Ajoute le dépôt de CISOFY pour bénéficier de la dernière version (à réaliser en root) :

```bash
# Installation de gnupg
apt install gnupg

# Installation de curl
apt install curl

# Téléchargement de la clé GPG
curl -fsSL https://packages.cisofy.com/keys/cisofy-software-public.key | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/cisofy-software-public.gpg

# Ajout du dépôt Cisofy dans les sources list
echo "deb [arch=amd64,arm64 signed-by=/etc/apt/trusted.gpg.d/cisofy-software-public.gpg] https://packages.cisofy.com/community/lynis/deb/ stable main" | sudo tee /etc/apt/sources.list.d/cisofy-lynis.list

# Actualisation de la base de données des packages locaux avec les nouvelles données du référentiel
apt update

# Installation de lynis
apt install -y lynis

# Vérification de la version
root@debian:~# lynis update info
 == Lynis ==
  Version            : 3.1.1
  Status             : Up-to-date
  Release date       : 2024-03-17
  Project page       : https://cisofy.com/lynis/
  Source code        : https://github.com/CISOfy/lynis
  Latest package     : https://packages.cisofy.com/
2007-2021, CISOfy - https://cisofy.com/lynis/
```

### Découverte

Pour afficher les commandes et options disponibles, exécute simplement la commande `lynis` :

```bash
root@debian:~# lynis

[ Lynis 3.1.1 ]

################################################################################
  Lynis comes with ABSOLUTELY NO WARRANTY. This is free software, and you are
  welcome to redistribute it under the terms of the GNU General Public License.
  See the LICENSE file for details about using this software.

  2007-2021, CISOfy - https://cisofy.com/lynis/
  Enterprise support available (compliance, plugins, interface and tools)
################################################################################


[+] Initializing program
------------------------------------


  Usage: lynis command [options]


  Command:

    audit
        audit system                  : Perform local security scan
        audit system remote <host>    : Remote security scan
        audit dockerfile <file>       : Analyze Dockerfile

    show
        show                          : Show all commands
        show version                  : Show Lynis version
        show help                     : Show help

    update
        update info                   : Show update details


  Options:

    Alternative system audit modes
    --forensics                       : Perform forensics on a running or mounted system
    --pentest                         : Non-privileged, show points of interest for pentesting

    Layout options
    --no-colors                       : Don't use colors in output
    --quiet (-q)                      : No output
    --reverse-colors                  : Optimize color display for light backgrounds
    --reverse-colours                 : Optimize colour display for light backgrounds

    Misc options
    --debug                           : Debug logging to screen
    --no-log                          : Don't create a log file
    --profile <profile>               : Scan the system with the given profile file
    --view-manpage (--man)            : View man page
    --verbose                         : Show more details on screen
    --version (-V)                    : Display version number and quit
    --wait                            : Wait between a set of tests
    --slow-warning <seconds>  : Threshold for slow test warning in seconds (default 10)

    Enterprise options
    --plugindir <path>                : Define path of available plugins
    --upload                          : Upload data to central node

    More options available. Run '/usr/sbin/lynis show options', or use the man page.


  No command provided. Exiting..
```

Pour afficher toutes les commandes disponibles :

```bash
root@debian:~# lynis show

  Provide an additional argument

    lynis show categories
    lynis show changelog
    lynis show commands
    lynis show dbdir
    lynis show details
    lynis show environment
    lynis show eol
    lynis show groups
    lynis show help
    lynis show hostids
    lynis show includedir
    lynis show language
    lynis show license
    lynis show logfile
    lynis show man
    lynis show options
    lynis show os
    lynis show pidfile
    lynis show plugindir
    lynis show profiles
    lynis show release
    lynis show releasedate
    lynis show report
    lynis show settings
    lynis show tests
    lynis show version
    lynis show workdir



Extended help about the show command can be provided with: /usr/sbin/lynis show commands show
```

Pour afficher toutes les options disponibles :

```bash
root@debian:~# lynis show options
--auditor
--cronjob (--cron)
--debug
--developer
--devops
--forensics
--help (-h)
--log-file
--manpage (--man)
--no-colors
--no-log
--no-plugins
--pentest
--profile
--plugin-dir
--quick (-Q)
--quiet (-q)
--report-file
--reverse-colors
--tests
--tests-from-category
--tests-from-group
--usecwd
--upload
--verbose
--version (-V)
--wait
--warnings-only
```

## 🔬 Premier audit

Pour lancer un audit sur l'ensemble de ton système, exécute la commande suivante :

```bash
root@debian:~# lynis audit system
```

L'utilisation de `sudo` est nécessaire pour permettre à **Lynis** d'accéder à toutes les informations nécessaires.  
Tu peux aussi lancer directement l'audit avec l'utilisateur `root`.
{:.alert-info}

**Lynis** affiche le **rapport d'analyse en temps réel** pendant l'audit et sauvegarde ce rapport dans le fichier `/var/log/lynis-report.dat`. Les logs de l'outil sont enregistrés dans le fichier `/var/log/lynis.log` :

```bash
root@debian:~# ls -l /var/log/
...
-rw-r-----   1 root root            375470 10 juil. 10:29 lynis.log
-rw-r-----   1 root root             32547 10 juil. 10:29 lynis-report.dat
...
```

À chaque fois que tu relances un audit, ces fichiers sont écrasés, il n'y a pas de gestion de roulement.  
Donc si tu veux garder une trace des différents audits, sauvegarde-les en les renommant avec la date par exemple :
{:.alert-warning}

```bash
root@debian:~# mv /var/log/lynis.log /var/log/lynis-10-07-24_01.log
root@debian:~# mv /var/log/lynis-report.dat /var/log/lynis-report-10-07-24_01.dat
```

## 📊 Analyser le rapport

Dans la sortie du terminal, les vérifications effectuées sur le système sont organisées par **sections** et **catégories**. L'outil utilise des codes de couleur pour souligner l'importance des résultats :

- **Rouge** pour les éléments critiques ou les bonnes pratiques non respectées (un paquet manquant, par exemple), c'est-à-dire que ton système ne respecte pas ce point
- **Jaune** pour les suggestions ou le respect partiel de la recommandation (disons que c'est un plus de respecter un point mis en évidence avec cette couleur, non prioritaire)
- **Vert** pour les points où la configuration de ton système est conforme
- **Blanc**, lorsque c'est neutre

Chaque résultat d'analyse doit être **interprété par l'auditeur et vérifier sa signification** :  
→ Ce n'est pas parce que le rapport affiche "[ OK ]" que la cible analysée est correctement configurée, sûre (du point de vue de la sécurité) ou une bonne pratique  
→ Au contraire, chaque "[ AVERTISSEMENT ]" n'est pas forcément "mauvais", car les systèmes (et leurs exigences) sont différents.

En tant qu'auditeur, il est conseillé de prêter attention aux résultats et de vérifier l'influence du test sur ton système ou ta politique de sécurité.
{:.alert-info}

Vers la fin de l'audit, une section nommée ` -[ Lynis 3.1.1 Results ]-` affiche l'état général de ton système, y compris les warnings et les suggestions s'il y en a :

![](images/lynis-resultats-audit.png)

Dans la capture d'écran, il n'y a aucun `warning`, mais 42 `suggestions`.  
Chaque warning et suggestion est accompagné d'un code unique (exemple `BOOT-2122` pour la première suggestion de la capture) et d'un message descriptif.

Ce code peut être utilisé pour rechercher des informations supplémentaires dans la documentation de [**Lynis**](https://cisofy.com/lynis/controls/) ou sur internet.

Encore plus bas, dans la section `Lynis security scan details:` un score est présenté, il s'agit d'une mesure qui reflète l'état général du système. Ce score est exprimé en pourcentage et est calculé en fonction des vulnérabilités détectées, des configurations de sécurité et des bonnes pratiques.

Exemple de score d'audit :

```bash
  Lynis security scan details:

  Hardening index : 64 [############]
  Tests performed : 242
  Plugins enabled : 0
```

Un score élevé indique que ton système est bien configuré et qu'il respecte de nombreuses bonnes pratiques de sécurité. Inversement, un score bas suggère que des améliorations significatives sont nécessaires pour renforcer la sécurité de ton système.  
Tu peux considérer ce score comme un indicateur de progression dans ta sécurisation. Lorsque tu apportes des modifications recommandées par Lynis à ton système, il est important de ré-exécuter l'outil pour vérifier si les actions ont conduit à une amélioration du score.

## 🔒 Remédiation

Pour durcir ton système, tu peux commencer par les problèmes signalés comme "critique" avant de passer aux problèmes "recommandés".

Attention aux machines de production, on ne le répètera jamais assez.  
Avant d'effectuer des modifications sur un système, réalise des tests en environnement de laboratoire.
{:.alert-warning}

Étudions la suggestion suivante qui porte sur la configuration SSH :

![](images/lynis-suggestion-ssh.png)

Tu peux te rendre sur la documentation de Lynis et rechercher le code pour plus d'informations (même si les informations fournies dans le terminal sont assez claires...) :

![](images/lynis-documentation-recherche-code.png)

![](images/lynis-documentation-ssh-7408.png)

On va modifier la mauvaise configuration de notre serveur SSH :

```bash
root@debian:~# nano /etc/ssh/sshd_config
```

Et modifier la configuration concernée par l'avertissement :

```bash
AllowTcpForwarding no
```

Puis on relance l'audit et on observe si le résultat s'est amélioré.  
La suggestion a évidemment disparu.  
Et du coup, notre score a augmenté, il est passé de 64 % à 65 % !

![](images/lynis-score-apres-remediation.png)

Le tour est joué, c'est aussi simple que cela 😉

## ☝️ Résumé

Tu viens de terminer cette ressource sur le durcissement de ton serveur Linux avec l'outil Lynis.

En résumé, Lynis est un outil puissant que tu peux utiliser avant et après le déploiement de tes services. Il n'est pas intrusif et te propose des ajustements sans modifier tes configurations, te laissant le choix de les implémenter selon tes besoins spécifiques.  
Grâce à Lynis, tu peux auditer tes systèmes, détecter les vulnérabilités et assurer une sécurité optimale à chaque étape du cycle de vie de tes services.

> 🎁 **BONUS**  
> Il est important de noter que les modifications apportées lors des tests de durcissement peuvent être documentées de manière systématique.  
> En notant chaque modification, tu crées une base de connaissances précieuse qui peut être utilisée pour automatiser le processus de durcissement.
>
> Par exemple, tu peux utiliser un outil comme **Ansible** pour reproduire ces configurations sur d'autres systèmes de manière cohérente et rapide.  
> Cela t'aidera à maintenir un niveau de sécurité uniforme à travers tous tes serveurs, réduisant ainsi le risque d'erreurs humaines et assurant une conformité continue.

## 💪 Challenge

**Objectif du challenge :**  
Dans ce challenge, tu vas appliquer ce que tu as appris en auditant et durcissant un serveur Linux en utilisant l'outil Lynis.  
Ton objectif est de suivre un ensemble de tâches pour améliorer la sécurité du serveur et atteindre un score de durcissement minimum de 70 %.

**Livrable :**  
Un document récapitulatif de l'analyse initiale, des modifications apportées au système, et l'analyse finale.

**Étapes à suivre :**

1. **Préparation de l'environnement :**
    - Installe une machine virtuelle (VM) avec une distribution Linux Debian 12 Bookworm et les services de base suivants :
        - Un serveur web Apache
        - Un serveur SSH
        - L'environnement de bureau Gnome
2. **Installation de Lynis :**
    - Suis les étapes d'installation de Lynis pour obtenir la dernière version disponible.
    - Vérifie que Lynis est correctement installé en utilisant la commande `lynis --version`.
3. **Premier audit :**
    - Lance un audit initial en exécutant `lynis audit system`.
    - Analyse le rapport généré et note les recommandations et suggestions faites par Lynis.
    - Reporte les recommandations sur ton rapport récapitulatif.
4. **Durcissement :**
    - Applique les recommandations identifiées dans le rapport.
    - Utilise la documentation de Lynis et d'autres sources fiables pour comprendre et appliquer les modifications de configuration.
    - Note les modifications apportées dans ton rapport final.
5. Génère un rapport final en relançant un audit complet.
    - Assure-toi que ton score de durcissement est d'au moins 70 %.
    - Reporte le résultat final dans ton rapport.

### 🧐 Critères d'acceptation

* L'audit initial fait ressortir les recommandations
* Les tâches de durcissement sont documentées
* L'audit final affiche un score supérieur à 70 %
