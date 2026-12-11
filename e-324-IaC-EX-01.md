# EX 1 : Mon premier projet Terraform

## Objectifs

- Décrire un serveur web dans un fichier Terraform, puis le créer sur votre poste avec `terraform apply`.
- Découvrir Terraform **progressivement**, une commande par étape : `init`, `plan`, `apply`.
- Constater que Terraform est **idempotent** et qu'il corrige la **dérive**.
- Vérifier l'infrastructure dans la **CI**, comme le code : `fmt`, `validate` et `plan` sur chaque Pull Request.

> **Pourquoi Terraform, et pas Docker Compose ?**
> Docker Compose lance des conteneurs **sur une machine qui existe déjà**. Terraform **crée la machine et tout ce qui l'entoure** (serveurs, réseaux, DNS, bases de données…), chez un hébergeur ou dans le cloud, là où rien n'existe encore.
> Dans cet exercice, Terraform pilote Docker uniquement parce que c'est **gratuit et local** : Docker sert de **terrain d'entraînement**. Les commandes et la démarche sont exactement les mêmes avec un vrai fournisseur cloud ; seul le bloc `provider` change.

---

## Prérequis

1. Docker Desktop est lancé. Dans le terminal, la commande suivante doit répondre sans erreur :

```bash
docker ps
```

2. Terraform est installé. Dans un terminal PowerShell :

```powershell
scoop install terraform
terraform version
```

> Si plus tard `terraform plan` n'arrive pas à se connecter à Docker, lancez les commandes Terraform depuis PowerShell, après avoir tapé :
> `$env:DOCKER_HOST = "npipe:////./pipe/docker_engine"`

## Préparation du dépôt local

1. Sur GitHub, créez un nouveau dépôt **public** et **vide** (sans template, sans fichier README) nommé : `ex-iac-terraform`

2. Sur votre poste local (terminal Git Bash) :

```bash
git clone git@github.com:<votre_user>/ex-iac-terraform.git
```

3. Ouvrez dans VS Code le répertoire du repo :

> Dans la barre de votre Explorateur de documents, rendez-vous dans le répertoire `ex-iac-terraform`, tapez `cmd` dans la barre de l'explorateur, puis dans le terminal :

```bash
code .
```

4. À la racine du repo, créez le fichier `.gitignore` avec le contenu suivant :

```text
.terraform/
*.tfstate
*.tfstate.*
```

> Le fichier `terraform.tfstate` est la **mémoire** de Terraform : il peut contenir des données sensibles. Il ne doit **jamais** être versionné.

## Étape 1 – Décrire le serveur web dans `main.tf`

1. Créez le répertoire `infra` et le fichier `main.tf` :

```bash
mkdir infra
touch infra/main.tf
```

2. Ajoutez le contenu suivant dans `infra/main.tf` :

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

resource "docker_image" "nginx" {
  name = "nginx:1.28-alpine"
}

resource "docker_container" "web" {
  name  = "web"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = 8080
  }

  upload {
    content = "<h1>Bonjour IaC</h1>"
    file    = "/usr/share/nginx/html/index.html"
  }
}
```

> Ce fichier décrit **ce que l'on veut obtenir** : une image nginx et un conteneur qui sert une page sur le port 8080. Il ne contient **aucune commande** pour y arriver : c'est Terraform qui s'en charge.

## Étape 2 – Créer le serveur avec `init`, `plan` et `apply`

1. Dans le terminal, placez-vous dans le répertoire `infra` :

```bash
cd infra
```

2. Téléchargez le fournisseur Docker :

```bash
terraform init
```

3. Affichez ce que Terraform va faire, **sans rien modifier** :

```bash
terraform plan
```

4. Appliquez, puis confirmez en tapant `yes` :

```bash
terraform apply
```

5. Ouvrez http://localhost:8080 dans votre navigateur : la page « Bonjour IaC » s'affiche.

6. Revenez à la racine du repo, puis ajoutez et validez les fichiers :

```bash
cd ..
git add .gitignore infra/main.tf infra/.terraform.lock.hcl
git commit -m "Étape 2: serveur web décrit en Terraform"
git push
```

> Question : *Combien de ressources le plan annonce-t-il ? Vous n'avez tapé aucune commande `docker` : qu'avez-vous décrit, et qu'a fait Terraform à votre place ?*

Le plan annonce **2 ressources à créer** : `docker_image.nginx` et `docker_container.web` (`Plan: 2 to add, 0 to change, 0 to destroy`).

J'ai décrit seulement **ce que je veux obtenir** : une image nginx, un conteneur appelé `web`, le port 8080 ouvert et une page HTML. Terraform a fait le reste : il a téléchargé l'image, créé le conteneur, publié le port 8080 et copié la page dans `/usr/share/nginx/html/index.html`. Il a appelé l'API Docker à ma place. La page `http://localhost:8080` affiche bien « Bonjour IaC ».

## Étape 3 – Relancer sans rien changer

Relancez le plan **sans modifier** le fichier :

```bash
cd infra
terraform plan
```

> Question : *Que dit le plan ? Quel mot vu en cours décrit ce comportement ?*

Le plan répond : `No changes. Your infrastructure matches the configuration.` Il rafraîchit l'état des deux ressources, les compare à la configuration, puis ne propose rien.

Le mot du cours est **idempotence** : appliquer plusieurs fois la même configuration donne le même résultat. Le deuxième `apply` ne change rien.

## Étape 4 – Supprimer le conteneur à la main

Quelqu'un supprime le conteneur sans passer par Terraform :

```bash
docker rm -f web
terraform plan
terraform apply
```

Ouvrez le fichier `infra/terraform.tfstate` dans VS Code.

> Question : *Comment appelle-t-on ce qui s'est passé ? Comment Terraform sait-il ce qui existe déjà ?*

C'est une **dérive** (*drift*) : la réalité a changé sans passer par Terraform.

Le plan ne propose que le conteneur : `1 to add, 0 to change, 0 to destroy`. L'image existe toujours, donc Terraform ne la recrée pas. Après `terraform apply`, le conteneur `web` revient et la page répond encore.

Terraform sait ce qui existe grâce au fichier d'état `terraform.tfstate`. Ce fichier garde, pour chaque ressource du code, son identifiant réel chez le fournisseur (ici `docker_container.web` avec son `id` de conteneur) et les attributs déjà connus. Au moment du plan, Terraform relit la ressource réelle (*refresh*) et compare trois choses : le code, le state et la réalité.

## Étape 5 – Modifier la page

1. Dans `main.tf`, remplacez le texte de la page par `<h1>Bonjour IaC, version 2</h1>`.

2. Affichez le plan, **sans appliquer** :

```bash
terraform plan
```

> Question : *Le conteneur est-il modifié sur place (`~`) ou détruit puis recréé (`-/+`) ? Pourquoi faut-il lire le plan avant d'appliquer ?*

Il est **détruit puis recréé** : le plan affiche `-/+ destroy and then create replacement`, `# docker_container.web must be replaced`, et les lignes `~` ne sont que des attributs qui seront recalculés.

La raison : le bloc `upload` ne peut pas être changé sur un conteneur qui tourne. Le fournisseur marque cet attribut comme « forces replacement ».

Il faut lire le plan avant d'appliquer pour voir cette conséquence **avant** de la subir : ici le service est coupé quelques secondes et l'identifiant du conteneur change. Pour une base de données, un `-/+` peut vouloir dire une perte de données.

3. Appliquez, vérifiez la page dans le navigateur, puis commitez :

```bash
terraform apply
cd ..
git commit -am "Étape 5: modification de la page"
git push
```

## Étape 6 – Vérifier l'infrastructure dans la CI

En semaine 3, la CI vérifiait votre code (lint) avant chaque fusion. Ici, elle va faire la même chose pour votre infrastructure : **vérifier** les fichiers Terraform et **montrer le plan** sur chaque Pull Request. Elle n'applique rien.

1. Testez d'abord les deux commandes de vérification en local, dans `infra` :

```bash
cd infra
terraform fmt        # met les fichiers .tf en forme (comme Prettier)
terraform validate   # vérifie que la configuration est correcte (comme ESLint)
```

2. Revenez à la racine du repo et créez une branche :

```bash
cd ..
git switch -c feature/terraform-ci
```

3. Créez le fichier `.github/workflows/terraform.yml` :

```bash
mkdir -p .github/workflows
touch .github/workflows/terraform.yml
```

4. Ajoutez le contenu suivant :

```yaml
name: Terraform CI

on:
  pull_request:

jobs:
  terraform:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: infra
    steps:
      - uses: actions/checkout@v5
      - uses: hashicorp/setup-terraform@v3

      - name: Vérifier la mise en forme
        run: terraform fmt -check
      - name: Initialiser
        run: terraform init
      - name: Vérifier la configuration
        run: terraform validate
      - name: Afficher le plan
        run: terraform plan
```

5. Ajoutez, validez et publiez la branche :

```bash
git add .github/workflows/terraform.yml infra/main.tf
git commit -m "Étape 6: CI Terraform"
git push -u origin feature/terraform-ci
```

6. Sur GitHub, ouvrez une **Pull Request** vers `main`. Dans l'onglet **Actions**, ouvrez l'exécution et lisez le plan dans le log de l'étape « Afficher le plan ».

> Question : *Le plan de la CI annonce la création de 2 ressources, alors que votre conteneur existe déjà sur votre poste. Pourquoi ?*

Parce que la CI tourne sur une **machine neuve**, et le fichier `terraform.tfstate` n'est **pas versionné** (il est dans `.gitignore`). La CI n'a donc aucun état : pour elle, rien n'existe, et elle veut créer les 2 ressources.

Le state local est propre à chaque poste. Pour partager l'état entre le poste, la CI et les autres membres de l'équipe, il faut un **backend distant** (S3, Azure Storage, Terraform Cloud…), avec un verrou pour éviter deux `apply` en même temps.

7. Cassez volontairement la mise en forme : dans `main.tf`, ajoutez des espaces devant `name  = "web"`, puis commitez et poussez sur la même branche. Observez la CI, corrigez avec `terraform fmt`, puis poussez à nouveau.

> Question : *Quelle étape a échoué ? Quel outil de la semaine 3 jouait le même rôle pour le code JavaScript ?*

L'étape **« Vérifier la mise en forme »** échoue : `terraform fmt -check` sort en erreur quand un fichier n'est pas bien formaté. Vérifié en local : avec des espaces en trop devant `name`, la commande liste `main.tf` et sort en erreur (code 3) ; après `terraform fmt`, elle sort en code 0.

Pour le JavaScript, c'était **Prettier** (mise en forme) et **ESLint** (règles de code) dans la CI de la semaine 3. Ici, `terraform fmt` joue le rôle de Prettier et `terraform validate` celui d'ESLint.

8. Quand la CI est verte, faites relire la Pull Request par votre binôme, puis fusionnez-la.

> Question : *Pour que la CI puisse aussi faire l'`apply`, que lui manquerait-il ? Aidez-vous de la slide « Terraform dans le pipeline CI/CD ».*

Il manquerait :

- un **backend distant** pour le state, partagé et verrouillé, sinon la CI repart de zéro à chaque fois ;
- des **identifiants** pour le fournisseur cible, stockés dans les **secrets** du dépôt (jamais dans le code) ;
- une **cible** réelle : ici il faudrait un moteur Docker dans le runner, ou plutôt un vrai fournisseur cloud avec un environnement de recette ;
- un **déclenchement contrôlé** : `apply` seulement après fusion sur `main`, ou manuel avec approbation, et jamais sur une Pull Request ouverte ;
- des **règles de protection** sur la branche, pour que la CI verte soit obligatoire avant fusion.

## Étape 7 – Ajouter vos réponses de l'exercice dans votre repo

Ajoutez ce fichier Markdown complété dans le repo, puis commitez et publiez sur le repo distant.

> Fait : `e-324-IaC-EX-01.md` est complété et commité à la racine du repo.

---

## Pour aller plus loin (facultatif)

- **Une variable** : déclarez `variable "port"` dans `infra/variables.tf`, utilisez `var.port` à la place de `8080`, et passez la valeur avec `terraform apply -var="port=8081"`.
- **Une ressource de plus** : ajoutez un réseau `docker_network`, rattachez-y le conteneur avec un bloc `networks_advanced`, puis lisez le plan : quelles ressources sont ajoutées, lesquelles sont recréées ?
