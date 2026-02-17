# KUBERNETES - ORCHESTRER SES CONTENEURS

## TP 02 - INSTALLATION ET CONFIGURATION (macOS)

## 1 Objectifs

- Mise en place d'un environnement « kubernetes » local pour le développement avec « Minikube » et « kubectl » sur macOS.
- La configuration de l'environnement.

## 2 Introduction

La mise en place d'un environnement pour apprendre Kubernetes n'est pas une opération simple et réclame de nombreuses connaissances au niveau système. Il est par ailleurs fortement recommandé d'avoir de solides connaissances sur macOS et Unix en général :

- Gestion des process d'un système.
- Gestion des utilisateurs.
- Gestion des espaces disques.

Il existe des alternatives tout à fait viables pour surpasser ces difficultés et la possibilité d'avoir un cluster « Kubernetes » clés en main, en utilisant par exemple :

- L'offre managée des fournisseurs cloud :
  - 300 chez Google à consommer sur un an.
  - 200 chez Azure à consommer sur un an.
  - Période d'essai gratuite chez Amazon pendant 1 an.
- L'offre en ligne « <https://labs.play-with-k8s.com/> »
- Docker Desktop pour macOS (inclut Kubernetes natif)

## 3 Installation

Pour la mise en place de K8s notre choix s'est porté sur « Minikube ».

Minikube est un projet qui a pour but de fournir un environnement bac à sable à un utilisateur pour expérimenter le fonctionnement de Kubernetes. Ce mécanisme n'a pas vocation à servir à l'hébergement d'application en production, mais à expérimenter en toute sécurité le fonctionnement de Kubernetes. À noter qu'il existe des alternatives comme « k3s », « kind », « MicroK8s ».

L'installation du cluster Kubernetes par Minikube utilise un driver pour approvisionner les instances « nodes ». Ces instances peuvent être soit des containers Docker ou des machines virtuelles (pilotée par un hyperviseur). À noter qu'il existe de nombreux choix d'hyperviseurs comme HyperKit, VirtualBox ou VMware Fusion sous macOS. Dans cet atelier on a choisi docker.

![installer un hyperviseur doc officiel](<capture/Capture d’écran 2026-02-17 à 14.20.44.png>)

Positionnez-vous dans votre répertoire utilisateur :

```bash
cd ~
```

### 3.1 Installation de docker

#### Téléchargement direct

Téléchargez Docker Desktop pour macOS depuis <https://docs.docker.com/desktop/setup/install/mac-install/>

Suivre les instructions

Installez le fichier .dmg et lancez l'application Docker.

![installation de docker](<capture/Capture d’écran 2026-02-17 à 14.26.36.png>)

Vérifiez l'installation :

```bash
docker version
```

![cmd docker version](<capture/Capture d’écran 2026-02-17 à 14.16.50.png>)

### 3.2 Mise en place de la commande kubectl

« kubectl » est le point d'entrée universel pour contrôler tous les types de cluster Kubernetes. C'est un client en ligne de commande qui communique en REST avec l'API d'un cluster.

L'administration de Kubernetes réclame de nombreux utilitaires qui sont rarement disponibles sous forme de paquets système prêts à l'emploi ou, lorsque c'est le cas, avec des versions qui ne sont pas à jour. D'autant plus que chaque outil va réclamer une suite d'actions immuables :

- Visiter le site de l'outil
- Télécharger et décompresser une archive
- Copier le binaire dans un emplacement accessible à l'utilisateur

De fait, disposer d'outils prêts à l'emploi à la bonne version peut réclamer un certain effort. Cette situation a poussé Alex Ellis à créer « Arkade ».

L'installation se fait avec cette instruction :

#### Avec Homebrew

```bash
brew install kubectl
kubectl version --short
```

Une autre alternative des instructions d'installation sont récupérables sur l'emplacement suivant : <https://kubernetes.io/fr/docs/tasks/tools/install-kubectl/>

![kubectl avec homebrew](<capture/Capture d’écran 2026-02-17 à 14.32.50.png>)

![cmd vesrion kubectl](<capture/Capture d’écran 2026-02-17 à 14.34.50.png>)

### 3.3 Installation de Minikube

Minikube se présente sous la forme d'un binaire à télécharger. Il faut le placer dans les chemins de l'utilisateur (variable d'environnement PATH) afin de pouvoir s'en servir.

#### Installation avec Homebrew

<https://kubernetes.io/fr/docs/tasks/tools/install-minikube/>

```bash
brew install minikube
```

![docs k8s pour minikube](<capture/Capture d’écran 2026-02-17 à 14.36.37.png>)

On peut aussi utiliser le site officiel <https://minikube.sigs.k8s.io/docs/start/>.

Afin de vous assurer que l'installation est correcte, lancez la commande :

```bash
minikube version
```

![version de minikube](<capture/Capture d’écran 2026-02-17 à 14.38.50.png>)

### 3.4 Configuration

Pour permettre à « kubectl » et « minikube » de compléter le nom des commandes et ressources avec `<Tab>`, il est utile d'installer l'auto-complétions pour Zsh et de la configurer avec les commandes suivantes :

```bash
source <(kubectl completion zsh)
echo "[[ $commands[kubectl] ]] && source <(kubectl completion zsh)" >> ~/.zshrc
source <(minikube completion zsh)
echo "[[ $commands[minikube] ]] && source <(minikube completion zsh)" >> ~/.zshrc
```

![auto-compléction doc kubernetes](<capture/Capture d’écran 2026-02-17 à 14.47.21.png>)

On peut aussi créer des alias et ajouter l'autocomplétions avec les instructions suivantes :

```bash
alias kc='kubectl'
complete -o default -F start_kubectl kc
```

Ensuite rafraîchir la session avec :

```bash
source ~/.zshrc
```

## 4 Déploiement et exploration du cluster avec Minikube

L'instruction start de minikube permet deux choses : le démarrage du cluster et la création de la machine Minikube.

On va créer un nouveau profile « kubelabs »

```bash
minikube start -p kubelabs --kubernetes-version v1.25.0 --vm-driver docker --container-runtime containerd --memory 3072 --cni calico
```

**Pour Apple Silicon :**

```bash
minikube start -p kubelabs --kubernetes-version v1.31.0 --driver docker --container-runtime containerd --memory 3072 --cni calico --cpus 4
```

> Ajout et modification des paramètre suivants :
> --kubernetes-version v1.31.0 : Version récente
> --vm-driver : Ancien paramètre remplacer par --driver
> --cpus 4 pour Apple Silicon

![cmd minikube start](<capture/Capture d’écran 2026-02-17 à 15.03.27.png>)

![fin de cmd minikube start](<capture/Capture d’écran 2026-02-17 à 15.05.06.png>)

Listez les profiles

```bash
minikube profile list
```

![cmd minikube profile list](<capture/Capture d’écran 2026-02-17 à 15.07.22.png>)

Basculez dans le nouveau profile « kubelabs »

```bash
minikube profile kubelabs
```

![cmd minikube profile kubelabs](<capture/Capture d’écran 2026-02-17 à 15.08.22.png>)

Vérifier le « status » du cluster K8s

```bash
minikube status
```

![cmd minikube status](<capture/Capture d’écran 2026-02-17 à 15.08.32.png>)

Pour explorer notre cluster K8s on va commencer par lister les « nodes » du cluster

```bash
kubectl get nodes
```

![cmd kubectl get nodes](<capture/Capture d’écran 2026-02-17 à 15.08.41.png>)

Ajoutez un node avec la commande suivante :

```bash
minikube node add --worker
```

![cmd minikube node add --worker](<capture/Capture d’écran 2026-02-17 à 15.08.54.png>)

Accédez à la machine (node) contrôle plane

```bash
minikube ssh
```

![cmd minikube ssh](<capture/Capture d’écran 2026-02-17 à 15.10.18.png>)

Sortez de la machine master (CTRL + D)

![cmd pour logout](<capture/Capture d’écran 2026-02-17 à 15.11.22.png>)

Accédez à la machine (node) worker

```bash
minikube ssh -n kubelabs-m02
```

![cmd minikube ssh -n kubelabs-m02](<capture/Capture d’écran 2026-02-17 à 15.12.01.png>)

Sortez de la machine worker (CTRL + D)

![cmd pour logout](<capture/Capture d’écran 2026-02-17 à 15.11.22.png>)

Minikube embarque des extensions qui permettent de prendre en charge certaines fonctions, comme :

- La persistance de données,
- Le tableau de bord (dashboard en anglais) de Kubernetes,
- La publication via proxy inverse (reverse proxy en anglais) d'applications déployées dans Kubernetes,
- La brique heapster,
- La gestion des GPU type Nvidia.

L'instruction « addons » suivie du mot-clé « list » permet de récupérer les extensions (plugins) disponibles. Ci-dessous la commande correspondante :

```bash
minikube addons list
```

![cmd minikube addons list](<capture/Capture d’écran 2026-02-17 à 15.14.08.png>)
