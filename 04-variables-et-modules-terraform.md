# 04 — Variables, outputs et modules Terraform

## Objectifs de certification

- **4c–4d** (variables, outputs et types complexes).  
- **5** (modules) de Terraform Associate 004.  


À la fin de ce chapitre, vous devez être capable de :

- Déclarer et utiliser des variables d'entrée.
- Reconnaître les types primitifs et complexes.
- Fournir des valeurs aux variables de différentes manières.
- Exposer des valeurs avec les outputs.
- Comprendre la portée des variables et des outputs.
- Distinguer le module racine des modules enfants.
- Faire communiquer plusieurs modules à l'aide des variables et des outputs.
- Comprendre comment réutiliser des modules locaux ou publiés dans le Terraform Registry.

---

# 3.1 — Variables d'entrée

## Pourquoi utiliser des variables ?

Les variables permettent de rendre une configuration Terraform réutilisable et flexible.

Sans variables, certaines valeurs sont écrites directement dans les ressources. Si l'on souhaite modifier le nom d'une VPC ou son CIDR, il faut alors modifier le code de la ressource.

Avec les variables, les valeurs sont séparées de la logique de création des ressources.

### Exemple : création d'une VPC

Sans variable :

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "production-vpc"
  }
}
```

Avec des variables :

```hcl
variable "cidr_block" {
  description = "CIDR de la VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "vpc_name" {
  description = "Nom de la VPC"
  type        = string
  default     = "production-vpc"
}

resource "aws_vpc" "main" {
  cidr_block = var.cidr_block

  tags = {
    Name = var.vpc_name
  }
}
```

Une variable est déclarée avec le bloc `variable` et utilisée dans la configuration avec la syntaxe :

```hcl
var.<nom_de_la_variable>
```

Par exemple :

```hcl
cidr_block = var.cidr_block
```

Ici, `var.cidr_block` représente la valeur fournie à la variable `cidr_block`.

## Anatomie d'une variable

```hcl
variable "vpc_name" {
  description = "Nom de la VPC"
  type        = string
  default     = "production-vpc"
}
```

| Attribut | Rôle |
|---|---|
| `variable "vpc_name"` | Déclare une variable appelée `vpc_name` |
| `description` | Explique le rôle de la variable |
| `type` | Définit le type de valeur attendu |
| `default` | Définit une valeur utilisée si aucune autre valeur n'est fournie |

La valeur `default` est facultative. Si elle est absente, Terraform demande une valeur lorsque celle-ci est nécessaire et qu'aucune autre source ne la fournit.

---

# 3.2 — Types de données

Terraform propose plusieurs types pour définir les valeurs acceptées par les variables.

## Types primitifs

| Type | Description | Exemple |
|---|---|---|
| `string` | Chaîne de caractères | `"production"` |
| `number` | Nombre entier ou décimal | `3` ou `10.5` |
| `bool` | Valeur booléenne | `true` ou `false` |

Exemples :

```hcl
variable "environment" {
  type    = string
  default = "production"
}

variable "instance_count" {
  type    = number
  default = 2
}

variable "enable_monitoring" {
  type    = bool
  default = true
}
```

## Types complexes

Les types complexes permettent de représenter des collections de valeurs ou des structures plus élaborées.

| Type | Description | Exemple |
|---|---|---|
| `list(string)` | Liste ordonnée de chaînes | `["dev", "test", "prod"]` |
| `set(string)` | Ensemble de chaînes uniques | `toset(["dev", "test"])` |
| `map(string)` | Association clé/valeur | `{ Environment = "dev" }` |
| `object({...})` | Objet composé d'attributs typés | `{ name = string, cidr = string }` |
| `tuple([...])` | Collection ordonnée dont les éléments peuvent avoir des types différents | `["web", 2, true]` |

### Exemple avec `map(string)`

On souhaite fournir plusieurs tags à une VPC :

```hcl
variable "vpc_tags" {
  type = map(string)

  default = {
    Environment = "production"
    Team        = "DevOps"
    Project     = "TerraformLab"
  }
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags       = var.vpc_tags
}
```

La variable `vpc_tags` contient une collection de paires clé/valeur. Chaque valeur doit être une chaîne de caractères.

### Exemple avec `list(string)`

On souhaite définir plusieurs zones de disponibilité :

```hcl
variable "availability_zones" {
  type    = list(string)
  default = ["us-east-1a", "us-east-1b"]
}
```

On peut accéder à un élément par son index :

```hcl
var.availability_zones[0]
```

Cela retourne `"us-east-1a"`.

### Exemple avec `object`

```hcl
variable "network_config" {
  type = object({
    name = string
    cidr = string
  })

  default = {
    name = "production-vpc"
    cidr = "10.0.0.0/16"
  }
}
```

Utilisation :

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.network_config.cidr

  tags = {
    Name = var.network_config.name
  }
}
```

**À retenir :** le type d'une variable permet à Terraform de contrôler la nature des valeurs reçues et de détecter certaines erreurs de configuration.

---

# 3.3 — Fournir des valeurs aux variables

Une variable peut recevoir sa valeur de plusieurs sources.

Prenons cette déclaration :

```hcl
variable "vpc_name" {
  type    = string
  default = "default-vpc"
}
```

## Méthode 1 : valeur par défaut

Si aucune autre valeur n'est fournie, Terraform utilise :

```text
default-vpc
```

## Méthode 2 : fichier `terraform.tfvars`

Créer un fichier `terraform.tfvars` :

```hcl
vpc_name  = "production-vpc"
cidr_block = "10.0.0.0/16"
```

Terraform charge automatiquement ce fichier.

## Méthode 3 : fichier de variables personnalisé

Créer un fichier `dev.tfvars` :

```hcl
vpc_name   = "development-vpc"
cidr_block = "10.1.0.0/16"
```

Exécuter :

```bash
terraform plan -var-file="dev.tfvars"
```

## Méthode 4 : option `-var`

```bash
terraform plan -var="vpc_name=testing-vpc"
```

Cette méthode permet de fournir directement une valeur depuis la ligne de commande.

## Méthode 5 : variable d'environnement

Sous Linux :

```bash
export TF_VAR_vpc_name="staging-vpc"
terraform plan
```

Terraform reconnaît les variables d'environnement qui commencent par `TF_VAR_`.

## Ordre de priorité des valeurs

Lorsque plusieurs sources fournissent une valeur à une même variable, Terraform applique un ordre de priorité.

De la priorité la plus faible à la plus élevée :

1. Valeur `default` dans le bloc `variable`.
2. Variables d'environnement `TF_VAR_*`.
3. Fichier `terraform.tfvars`.
4. Fichiers `*.auto.tfvars`, selon leur ordre de chargement.
5. Fichiers fournis avec `-var-file` ou `-var`, selon les règles de priorité de Terraform et l'ordre des arguments.

En pratique, les valeurs explicitement fournies en ligne de commande ont priorité sur les valeurs définies dans les fichiers de variables.

---

# 3.4 — Outputs

## Pourquoi utiliser des outputs ?

Les outputs permettent d'exposer des valeurs calculées par Terraform.

Par exemple, lorsqu'une VPC est créée sur AWS, AWS lui attribue un identifiant unique. Cet identifiant n'est pas connu à l'avance.

Il peut être utile de récupérer cet identifiant pour :

- L'afficher à la fin du déploiement.
- Le réutiliser dans une autre ressource.
- Le transmettre à un autre module.
- Le rendre disponible lorsqu'un module est utilisé par une autre configuration.

### Exemple : exposer l'identifiant d'une VPC

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "production-vpc"
  }
}

output "vpc_id" {
  description = "Identifiant de la VPC créée"
  value       = aws_vpc.main.id
}
```

Dans cet exemple :

- `aws_vpc.main` désigne la ressource VPC.
- `.id` désigne son identifiant attribué par AWS.
- `output "vpc_id"` expose cette valeur sous le nom `vpc_id`.

Afficher les outputs :

```bash
terraform output
```

Afficher uniquement l'identifiant :

```bash
terraform output vpc_id
```

## Différence entre variable et output

| Variable | Output |
|---|---|
| Reçoit une valeur en entrée | Expose une valeur en sortie |
| Déclarée avec `variable` | Déclaré avec `output` |
| Référencée avec `var.nom` | Référencé depuis un module parent avec `module.nom_module.nom_output` |
| Permet de paramétrer une configuration | Permet de communiquer une valeur calculée |

**À retenir :** une variable permet de transmettre une information à une configuration ou à un module. Un output permet d'exposer une information calculée par cette configuration ou ce module.

---

# 3.5 — Validation des variables

Le bloc `validation` permet de contrôler les valeurs fournies à une variable.

Exemple : on souhaite autoriser uniquement les environnements `dev`, `test` et `prod`.

```hcl
variable "environment" {
  description = "Environnement de déploiement"
  type        = string

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "L'environnement doit être dev, test ou prod."
  }
}
```

Si l'utilisateur fournit :

```hcl
environment = "development"
```

Terraform affiche une erreur, car cette valeur ne respecte pas la condition.

La validation permet donc d'éviter certaines erreurs avant la création des ressources.

Les conditions personnalisées sur les ressources et les outputs seront étudiées dans le chapitre consacré aux expressions et aux conditions.

---

# 3.6 — Comprendre les modules Terraform

## Qu'est-ce qu'un module ?

Un module Terraform est un ensemble de fichiers de configuration Terraform regroupés dans un même répertoire.

Il permet de regrouper des ressources qui réalisent une fonction précise et de réutiliser cette configuration dans plusieurs projets.

Par exemple, au lieu de déclarer directement toutes les ressources nécessaires à la création d'une VPC dans le fichier principal, on peut créer un module dédié à la gestion du réseau.

Un projet peut alors être organisé en plusieurs modules :

- Un module pour créer une VPC.
- Un module pour créer des subnets.
- Un module pour créer des instances EC2.
- Un module pour configurer les groupes de sécurité.

## 3.6.1 — Module racine (Root Module)

Le module racine est le module principal de la configuration Terraform.

Il correspond au répertoire depuis lequel on exécute les commandes Terraform, notamment :

```bash
terraform init
terraform plan
terraform apply
```

C'est généralement dans ce module que l'on retrouve :

- Le bloc `terraform`.
- La configuration des providers.
- Les appels aux modules enfants.
- Les variables globales de la configuration.
- Les outputs globaux.

Exemple :

```text
project/
├── main.tf
├── variables.tf
├── outputs.tf
└── modules/
```

Dans cette structure, `project/` est le module racine.

## 3.6.2 — Modules enfants (Child Modules)

Un module enfant est un module appelé depuis un autre module à l'aide du bloc `module`.

Il est généralement placé dans un sous-répertoire du projet ou récupéré depuis une source externe.

Un module enfant contient sa propre configuration et peut déclarer :

- Des ressources.
- Des variables d'entrée.
- Des outputs.
- Des appels à d'autres modules.

Exemple :

```text
project/
├── main.tf
└── modules/
    ├── vpc/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── subnet/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Ici :

- `project/` est le module racine.
- `modules/vpc/` est un module enfant.
- `modules/subnet/` est un autre module enfant.

## 3.6.3 — Différence entre module racine et module enfant

| Module racine | Module enfant |
|---|---|
| Point d'entrée de la configuration exécutée | Appelé par un autre module |
| Contient les appels aux modules enfants | Contient la logique réutilisable |
| Configure généralement le provider | Reçoit les valeurs nécessaires en entrée |
| Peut transmettre des valeurs aux modules enfants | Expose des valeurs avec des outputs |
| Peut afficher les outputs avec `terraform output` | Ses outputs sont accessibles par son module appelant |

**Point essentiel :** un module enfant ne récupère pas automatiquement les variables déclarées dans le module racine. Les valeurs doivent lui être transmises explicitement dans le bloc `module`.

---

# 3.7 — Communication entre modules : exemple VPC et Subnet

Nous allons maintenant reprendre une architecture AWS composée de deux modules :

1. Un module `vpc` chargé de créer une VPC.
2. Un module `subnet` chargé de créer un subnet dans cette VPC.

L'objectif est de comprendre comment transmettre l'identifiant d'une ressource créée dans un module vers un autre module.

## 3.7.1 — Architecture souhaitée

```text
                  MODULE RACINE
                  (project/main.tf)
                         |
             +-----------+-----------+
             |                       |
             v                       v
       MODULE VPC              MODULE SUBNET
       (vpccreation)           (subnetcreation)
             |                       |
             v                       |
        AWS VPC                      |
             |                       |
             | Output: vpc_id        |
             +---------------------->|
                                     |
                              Variable: vpc_id
                                     |
                                     v
                                AWS Subnet
```

Le déroulement est le suivant :

1. Le module VPC crée une VPC.
2. Il récupère l'identifiant de cette VPC.
3. Il expose cet identifiant avec un output.
4. Le module racine récupère cet output.
5. Le module racine transmet cette valeur au module Subnet.
6. Le module Subnet utilise cette valeur pour renseigner son attribut `vpc_id`.

## 3.7.2 — Structure du projet

```text
project/
├── main.tf
└── modules/
    ├── vpc/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── subnet/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

## 3.7.3 — Étape 1 : créer le module VPC

Le module VPC est responsable de la création de la VPC.

### Fichier `modules/vpc/variables.tf`

On déclare les variables nécessaires à la création de la VPC :

```hcl
variable "cidr_block" {
  description = "CIDR de la VPC"
  type        = string
}

variable "vpc_name" {
  description = "Nom de la VPC"
  type        = string
}
```

Le module attend donc deux valeurs :

- `cidr_block` : le bloc CIDR de la VPC.
- `vpc_name` : le nom de la VPC.

### Fichier `modules/vpc/main.tf`

On déclare la ressource AWS :

```hcl
resource "aws_vpc" "vpc_soir_code" {
  cidr_block = var.cidr_block

  tags = {
    Name = var.vpc_name
  }
}
```

Explication :

- `aws_vpc` est le type de ressource.
- `vpc_soir_code` est le nom local de cette ressource dans le module.
- `var.cidr_block` récupère la valeur transmise à la variable `cidr_block`.
- `var.vpc_name` récupère le nom transmis au module.

La ressource est créée à l'intérieur du module VPC. Elle n'est pas directement accessible depuis les autres modules.

### Fichier `modules/vpc/outputs.tf`

Nous souhaitons transmettre l'identifiant de la VPC au module racine.

```hcl
output "vpc_id" {
  description = "Identifiant de la VPC créée"
  value       = aws_vpc.vpc_soir_code.id
}
```

Cet output expose l'identifiant de la ressource VPC.

Attention à la distinction :

```hcl
aws_vpc.vpc_soir_code.id
```

est la référence à la ressource créée dans le module VPC.

```hcl
vpc_id
```

est le nom de l'output qui expose cette valeur.

L'output constitue donc une interface permettant au module appelant de récupérer une valeur produite par le module enfant.

## 3.7.4 — Étape 2 : créer le module Subnet

Le module Subnet doit créer un subnet dans la VPC créée précédemment.

Pour cela, il a besoin de trois valeurs :

- Le CIDR du subnet.
- Le nom du subnet.
- L'identifiant de la VPC.

### Fichier `modules/subnet/variables.tf`

```hcl
variable "cidr" {
  description = "CIDR du subnet"
  type        = string
}

variable "name" {
  description = "Nom du subnet"
  type        = string
}

variable "vpc_id" {
  description = "Identifiant de la VPC dans laquelle créer le subnet"
  type        = string
}
```

La variable `vpc_id` est particulièrement importante.

Le module Subnet ne crée pas la VPC et ne connaît pas directement la ressource déclarée dans le module VPC.

Il attend simplement de recevoir une chaîne de caractères contenant l'identifiant de la VPC.

### Fichier `modules/subnet/main.tf`

```hcl
resource "aws_subnet" "subbb" {
  vpc_id     = var.vpc_id
  cidr_block = var.cidr

  tags = {
    Name = var.name
  }
}
```

Explication :

- `var.vpc_id` représente l'identifiant reçu en entrée.
- `var.cidr` représente le CIDR du subnet.
- `var.name` représente le nom du subnet.

Le module utilise donc les valeurs qui lui sont transmises pour créer le subnet.

### Fichier `modules/subnet/outputs.tf`

On peut également exposer l'identifiant du subnet :

```hcl
output "id" {
  description = "Identifiant du subnet"
  value       = aws_subnet.subbb.id
}
```

Cet output sera accessible au module racine.

## 3.7.5 — Étape 3 : appeler les deux modules depuis le module racine

C'est l'étape la plus importante pour comprendre la communication entre les modules.

Dans le fichier `main.tf` du module racine :

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  profile = "lab-soir"
  region  = "us-east-1"
}

module "vpccreation" {
  source     = "./modules/vpc"
  cidr_block = "10.0.0.0/16"
  vpc_name   = "zaynouba"
}

module "subnetcreation" {
  source = "./modules/subnet"

  cidr = "10.0.1.0/24"
  name = "halloula"

  vpc_id = module.vpccreation.vpc_id
}
```

### Comprendre le premier appel : module VPC

```hcl
module "vpccreation" {
  source     = "./modules/vpc"
  cidr_block = "10.0.0.0/16"
  vpc_name   = "zaynouba"
}
```

- `module "vpccreation"` : nom donné à l'instance du module dans le module racine.
- `source` : chemin vers le répertoire du module enfant.
- `cidr_block` : valeur transmise à la variable `cidr_block` du module VPC.
- `vpc_name` : valeur transmise à la variable `vpc_name` du module VPC.

Le module racine fournit donc les valeurs d'entrée attendues par le module VPC.

### Comprendre le deuxième appel : module Subnet

```hcl
module "subnetcreation" {
  source = "./modules/subnet"

  cidr = "10.0.1.0/24"
  name = "halloula"

  vpc_id = module.vpccreation.vpc_id
}
```

La ligne importante est :

```hcl
vpc_id = module.vpccreation.vpc_id
```

Décomposons cette expression :

| Élément | Signification |
|---|---|
| `module` | Permet de référencer un module appelé |
| `vpccreation` | Nom du module appelé dans le module racine |
| `vpc_id` | Nom de l'output exposé par ce module |

La syntaxe générale est :

```hcl
module.<nom_du_module>.<nom_de_l_output>
```

Dans notre exemple :

```hcl
module.vpccreation.vpc_id
```

signifie : récupérer la valeur de l'output `vpc_id` du module `vpccreation`.

Cette valeur est ensuite affectée à l'argument `vpc_id` du module `subnetcreation`.

**Attention :** à gauche, `vpc_id` est l'argument correspondant à la variable d'entrée du module Subnet. À droite, `module.vpccreation.vpc_id` est l'output du module VPC.

Les deux noms peuvent être identiques, mais ils représentent deux éléments différents.

---

# 3.8 — Règles de communication et portée des modules

Cette partie est essentielle pour comprendre les restrictions d'accès entre les modules.

## 3.8.1 — Un module enfant ne voit pas automatiquement les variables du module racine

Supposons que le module racine déclare :

```hcl
variable "region" {
  type    = string
  default = "us-east-1"
}
```

Un module enfant ne peut pas utiliser directement :

```hcl
var.region
```

en supposant que cette variable est déclarée dans le module racine.

Chaque module possède son propre espace de configuration et ses propres variables d'entrée.

Pour transmettre cette valeur, le module racine doit la fournir explicitement :

```hcl
module "network" {
  source = "./modules/vpc"

  region = var.region
}
```

Le module enfant doit déclarer sa propre variable :

```hcl
variable "region" {
  type = string
}
```

La valeur est ensuite accessible dans le module enfant avec :

```hcl
var.region
```

## 3.8.2 — Un module enfant ne peut pas accéder directement aux ressources d'un autre module enfant

Par exemple, dans le module Subnet, cette référence n'est pas correcte :

```hcl
vpc_id = aws_vpc.vpc_soir_code.id
```

Pourquoi ?

Parce que la ressource `aws_vpc.vpc_soir_code` est déclarée dans le module VPC et non dans le module Subnet.

Le module Subnet ne connaît pas directement cette ressource.

La bonne approche consiste à :

1. Exposer l'identifiant de la VPC dans `modules/vpc/outputs.tf`.
2. Récupérer cet output dans le module racine.
3. Transmettre sa valeur au module Subnet.
4. Utiliser `var.vpc_id` dans le module Subnet.

Dans le module racine :

```hcl
module "subnetcreation" {
  source = "./modules/subnet"

  cidr   = "10.0.1.0/24"
  name   = "halloula"
  vpc_id = module.vpccreation.vpc_id
}
```

Dans le module Subnet :

```hcl
resource "aws_subnet" "subbb" {
  vpc_id     = var.vpc_id
  cidr_block = var.cidr
}
```

## 3.8.3 — Un output permet d'exposer uniquement les valeurs souhaitées

Un module peut créer plusieurs ressources, mais le module appelant ne peut pas accéder directement à toutes ces ressources.

Il peut accéder aux valeurs que le module enfant expose avec des outputs.

Par exemple, si le module VPC contient :

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "private" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

Le module appelant ne peut pas simplement écrire :

```hcl
module.network.aws_vpc.main.id
```

Cette syntaxe n'existe pas pour accéder aux ressources internes du module.

Il faut déclarer explicitement les outputs nécessaires :

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "private_subnet_id" {
  value = aws_subnet.private.id
}
```

Le module appelant peut alors utiliser :

```hcl
module.network.vpc_id
module.network.private_subnet_id
```

**À retenir :**

- Les ressources restent internes au module où elles sont déclarées.
- Les variables permettent de recevoir des valeurs.
- Les outputs permettent d'exposer des valeurs.
- Le module racine peut transmettre l'output d'un module enfant comme valeur d'entrée d'un autre module enfant.

## 3.8.4 — Peut-on utiliser directement `module.<nom>.<output>` dans un module enfant ?

La référence :

```hcl
module.vpccreation.vpc_id
```

est utilisable dans le module qui appelle `vpccreation` et qui a donc accès à cette instance de module.

Dans notre exemple, c'est le module racine qui appelle à la fois `vpccreation` et `subnetcreation`.

Le module Subnet, lui, ne déclare pas l'appel à `vpccreation`. Il reçoit simplement la valeur à travers sa variable :

```hcl
var.vpc_id
```

Si un module enfant doit lui-même appeler un autre module, il peut le faire avec son propre bloc `module`, puis utiliser les outputs de ce module qu'il appelle.

---

# 3.9 — Sources de modules

Terraform permet d'utiliser des modules provenant de différentes sources.

## Module local

Un module local est stocké dans un répertoire du projet.

```hcl
module "network" {
  source = "./modules/vpc"
}
```

C'est la méthode utilisée dans notre exemple VPC et Subnet.

## Module du Terraform Registry

Les modules publiés sur le Terraform Registry peuvent être réutilisés sans avoir à écrire toute leur configuration.

Exemple :

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.8.1"

  name = "production-vpc"
  cidr = "10.0.0.0/16"

  azs            = ["us-east-1a", "us-east-1b"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]
}
```

Cet exemple utilise un module communautaire pour créer une architecture VPC plus complète.

La version est illustrative : il faut vérifier la compatibilité et les arguments de la version choisie dans le Registry.

## Module depuis un dépôt Git

Un module peut également être récupéré depuis un dépôt Git :

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git"
}
```

---

# 3.10 — Versionnement et initialisation des modules

Pour un module publié dans le Terraform Registry, l'argument `version` permet de sélectionner une version ou une plage de versions compatible.

Exemple :

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.8"

  # Arguments du module
}
```

L'argument `version` ne s'utilise pas de la même manière pour un module local :

```hcl
module "vpc" {
  source = "./modules/vpc"
}
```

Après l'ajout d'un module ou la modification de sa source :

```bash
terraform init
```

Pour mettre à jour les versions des modules et providers selon les contraintes déclarées :

```bash
terraform init -upgrade
```

---

# 3.11 — Ordre d'exécution et dépendances entre modules

Dans notre exemple, le subnet dépend de la VPC.

Cette dépendance est exprimée par :

```hcl
vpc_id = module.vpccreation.vpc_id
```

Terraform comprend que le subnet a besoin de l'identifiant de la VPC.

Il construit automatiquement le graphe de dépendances et crée la VPC avant le subnet.

Il n'est donc pas nécessaire d'ajouter :

```hcl
depends_on = [module.vpccreation]
```

pour cette relation, puisque la référence à l'output crée déjà la dépendance.

Pour visualiser le graphe :

```bash
terraform graph
```

La commande peut produire un graphe au format DOT, qui peut ensuite être visualisé avec un outil compatible.

---

# 3.12 — Déployer l'exemple VPC et Subnet

Depuis le répertoire racine `project/`, exécuter les commandes suivantes :

### 1. Initialiser le projet

```bash
terraform init
```

Terraform télécharge le provider AWS et prépare les modules.

### 2. Formater les fichiers

```bash
terraform fmt -recursive
```

### 3. Vérifier la configuration

```bash
terraform validate
```

### 4. Prévisualiser les changements

```bash
terraform plan
```

### 5. Déployer l'infrastructure

```bash
terraform apply
```

Confirmer l'opération lorsque Terraform le demande.

### 6. Consulter les outputs

Si le module racine déclare des outputs, ils peuvent être consultés avec :

```bash
terraform output
```

Pour afficher l'output d'un module enfant, il est recommandé de le réexposer dans le module racine :

```hcl
output "vpc_id" {
  value = module.vpccreation.vpc_id
}

output "subnet_id" {
  value = module.subnetcreation.id
}
```

On peut alors exécuter :

```bash
terraform output vpc_id
terraform output subnet_id
```

### 7. Détruire l'infrastructure

```bash
terraform destroy
```

Cette commande supprime les ressources gérées par la configuration.

---

# 3.13 — À retenir pour l'examen Terraform Associate 004

| Notion | À retenir |
|---|---|
| Variable | Déclarée avec `variable` |
| Référence d'une variable | `var.nom` |
| Output | Expose une valeur calculée |
| Référence d'un output d'un module enfant | `module.nom_module.nom_output` |
| Module racine | Module depuis lequel les commandes Terraform sont exécutées |
| Module enfant | Module appelé depuis un autre module |
| `source` | Indique l'emplacement du module |
| `version` | Contraint la version d'un module Registry |
| `terraform init` | Initialise les providers et les modules |
| `terraform init -upgrade` | Met à jour les dépendances selon les contraintes |
| `terraform graph` | Affiche le graphe des dépendances |

## Les trois syntaxes à ne pas confondre

**1. Accéder à une variable dans un module :**

```hcl
var.vpc_id
```

**2. Accéder à un output d'un module appelé :**

```hcl
module.vpccreation.vpc_id
```

**3. Accéder à une ressource dans le module où elle est déclarée :**

```hcl
aws_vpc.vpc_soir_code.id
```

Ces trois références ont des rôles différents.

---

# 3.14 — Quiz de révision

### Question 1

Quelle syntaxe permet de référencer une variable appelée `region` ?

A. `module.region`

B. `var.region`

C. `output.region`

D. `aws.region`

### Question 2

Quel est le rôle d'un output Terraform ?

A. Recevoir une valeur depuis un fichier `.tfvars`.

B. Déclarer une nouvelle ressource.

C. Exposer une valeur calculée par une configuration ou un module.

D. Installer un provider.

### Question 3

Quelle est la différence entre le module racine et un module enfant ?

A. Le module racine est toujours stocké dans le Terraform Registry.

B. Le module enfant est le point d'entrée de toutes les commandes Terraform.

C. Le module racine appelle et orchestre les modules enfants.

D. Il n'existe aucune différence.

### Question 4

Le module `network` expose un output appelé `vpc_id`. Comment récupérer cette valeur depuis le module racine ?

A. `var.network.vpc_id`

B. `module.network.vpc_id`

C. `aws_vpc.network.id`

D. `output.network.vpc_id`

### Question 5

Un module enfant doit recevoir l'identifiant d'une VPC créée par un autre module enfant. Quelle est la bonne approche ?

A. Accéder directement à la ressource VPC depuis le module enfant.

B. Déclarer un output dans le module Subnet sans variable.

C. Exposer l'identifiant avec un output dans le module VPC, puis le transmettre à une variable du module Subnet depuis le module racine.

D. Copier manuellement l'identifiant dans le fichier `main.tf`.

### Question 6

Dans le module racine, on trouve :

```hcl
module "subnet" {
  source = "./modules/subnet"

  vpc_id = module.network.vpc_id
}
```

Dans le module Subnet, comment utiliser cette valeur ?

A. `module.network.vpc_id`

B. `var.vpc_id`

C. `output.vpc_id`

D. `aws_vpc.network.id`

### Correction du quiz

1. B
2. C
3. C
4. B
5. C
6. B

---

# 3.15 — Synthèse finale

Le mécanisme de communication entre modules peut être résumé ainsi :

```text
MODULE VPC
    |
    | Crée une VPC
    |
    v
aws_vpc.vpc_soir_code.id
    |
    | Exposé par
    v
output "vpc_id"
    |
    | Récupéré par le module racine
    v
module.vpccreation.vpc_id
    |
    | Transmis au module Subnet
    v
variable "vpc_id"
    |
    | Utilisée dans le module enfant
    v
var.vpc_id
    |
    v
aws_subnet.subbb
```

**La règle fondamentale :** les modules Terraform communiquent à travers des interfaces explicites. Les variables transmettent les informations vers un module, tandis que les outputs exposent les informations produites par ce module.
