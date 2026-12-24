# Module jt_vulnerability — Sécurité produits JamalsTech

Module Odoo 19 Community de suivi des vulnérabilités d'un composant jusqu'à la
correction des appareils sérialisés livrés aux clients. Les libellés, menus,
notifications et le bulletin PDF sont en français.

La documentation technique détaillée en LaTeX est disponible dans
[`docs/jt_vulnerability/documentation_technique.tex`](./docs/jt_vulnerability/documentation_technique.tex).

Les éléments de démonstration sont fictifs et clairement nommés « démo » ; ils
ne représentent pas les exports réels des TP. Les modèles CSV restent vides afin
de recevoir vos propres données.

## Installation locale

Prérequis : Docker Desktop avec Compose v2. Depuis la racine du dépôt :

```powershell
docker compose up -d
docker compose ps
```

Créez une base neuve nommée `JamalsTech` dans l'écran de création d'Odoo sur
[http://localhost:8069](http://localhost:8069), ou installez directement le
module en ligne de commande (PostgreSQL doit être démarré) :

```powershell
docker compose run --rm web odoo -d JamalsTech -i jt_vulnerability --stop-after-init --without-demo=True --http-interface=0.0.0.0
```

L'installation apporte les dépendances Community déclarées dans le manifeste :
`mail`, `product`, `stock`, `sale_management`, `sale_stock` et `project`. Pour
charger les données fictives de présentation, utilisez une base de démonstration
distincte et passez explicitement `--with-demo` :

```powershell
docker compose run --rm web odoo -d JamalsTechDemo -i jt_vulnerability --stop-after-init --with-demo --http-interface=0.0.0.0
```

Dans Odoo, mettez à jour la liste des applications, recherchez **Sécurité
produits**, puis sélectionnez **Installer**. Pour une mise à niveau ultérieure :

```powershell
docker compose run --rm web odoo -d JamalsTech -u jt_vulnerability --stop-after-init --without-demo=True --http-interface=0.0.0.0
```

## Rôles et préparation

Créez des utilisateurs internes dans **Paramètres → Utilisateurs**, puis
attribuez-leur le groupe **Sécurité des produits** approprié :

| Groupe | Utilisation |
|---|---|
| Lecteur (développeur) | Lecture des vulnérabilités, composants et appareils ; traitement de la tâche qui lui est assignée et proposition de la version corrigée. |
| Support | Notification des clients et saisie de la correction par appareil. |
| Analyste | Gestion des composants, composition produit et analyse des vulnérabilités. |
| Responsable | Confirmation, décision « Non concernée », publication, exceptions et clôture. |

Le développeur doit aussi être assigné comme utilisateur à la tâche de correction
dans Projet. La version corrigée est enregistrée depuis cette tâche ; le champ
reste en lecture seule sur la vulnérabilité. Les utilisateurs doivent disposer
d'une adresse électronique client pour envoyer une notification. Sans serveur
sortant, le message est mis en file d'attente et l'action n'exige pas de
connexion SMTP immédiate.

Configurez les articles suivis avec **Suivi d'inventaire** et un suivi par
**Numéro de série**. Chaque appareil vendu doit posséder un `stock.lot` et une
livraison sortante validée afin d'être pris en compte. Les modèles CSV vides à
compléter avec les exports du laboratoire sont dans
`addons/jt_vulnerability/data_import/` : clients, produits et fournisseurs.

## Démonstration en 10 minutes

Avec `JamalsTechDemo` (ou avec vos propres données de test) :

1. Ouvrez **Sécurité produits → Vulnérabilités** et sélectionnez une vulnérabilité
   de démonstration ou créez-en une. Renseignez composant, versions concernées et
   score CVSS, par exemple `9,8`.
2. Démarrez l'analyse. En tant que **Responsable**, confirmez : les numéros de
   série encore chez les clients sont recensés, le nombre d'appareils touchés
   est actualisé et une tâche liée est créée dans le projet de correction.
3. Ouvrez la tâche, assignez-la au développeur et faites-lui proposer une
   version du même composant qui n'est pas affectée. Le développeur l'enregistre
   depuis la tâche.
4. Passez la vulnérabilité en correction, puis faites publier le correctif par le
   **Responsable**. Sans version corrigée, la publication est refusée.
5. En tant que **Support**, ouvrez les appareils touchés, notifiez chaque client,
   puis marquez les appareils corrigés au fur et à mesure. Les courriels restent
   en attente si aucun serveur sortant n'est configuré.
6. Quand tous les appareils sont corrigés (ou en exception justifiée), clôturez
   la vulnérabilité en tant que **Responsable**. Depuis la fiche du client,
   utilisez **Imprimer → Bulletin de sécurité** pour obtenir son PDF.

La démo inclut quatre composants, trois produits, trois clients et dix numéros
de série livrés par des transferts validés. La vulnérabilité `DEMO-CVE-001`
touche exactement les trois appareils Atlas concernés. Les valeurs sont
uniquement des exemples fictifs, pas des données issues de vos TP.

## Tests

La commande suivante met à niveau le module et exécute ses tests
`TransactionCase` sur `JamalsTech` :

```powershell
docker compose run --rm web odoo -d JamalsTech -u jt_vulnerability --stop-after-init --test-enable --test-tags /jt_vulnerability --without-demo=True --http-interface=0.0.0.0
```

Pour vérifier l'installation vierge sans démo, utilisez la commande
d'installation plus haut avec un nom de base inédit. Pour vérifier le chargement
de la démo, utilisez `JamalsTechDemo` avec `--with-demo`.

---

# Gestion des prêts Odoo

Module complémentaire Odoo 19 permettant de suivre les prêts contractés et
accordés par l'entreprise. Un même enregistrement de prêt couvre les deux sens;
les écritures comptables dépendent du champ `direction`.

## Prérequis

- Docker Desktop et Docker Compose v2
- Un navigateur Web
- Le dépôt du projet

La pile Compose exécute Odoo 19 et PostgreSQL 16. Le module est monté depuis le
dossier `addons/` dans le conteneur Odoo.

## Installation et démarrage

Depuis la racine du dépôt :

```powershell
docker compose up -d
docker compose ps
docker compose logs -f web
```

Ouvrez [http://localhost:8069](http://localhost:8069). Au premier démarrage,
créez une base de données Odoo. Utilisez le mot de passe principal du gestionnaire
de bases configuré pour le conteneur Odoo (la valeur par défaut de l'image
officielle est `admin` si elle n'a pas été modifiée). Indiquez le nom de la base,
l'adresse courriel et le mot de passe de l'administrateur.

Installez le module dans Odoo :

1. Connectez-vous avec un compte administrateur Odoo.
2. Ouvrez **Applications** (Apps) et mettez à jour la liste des applications si
   Loan Management n'apparaît pas.
3. Recherchez **Loan Management**, puis sélectionnez **Installer** (Install).

Le module dépend des modules Odoo `account`, `mail` et `web`. Odoo les installe
automatiquement si nécessaire.

### Configuration comptable

Dans une base de développement, un responsable des prêts peut créer une
configuration provisoire depuis **Prêts → Initialiser la comptabilité de
démonstration** (Loans → Initialize Demo Accounting). L'assistant réutilise le
compte bancaire existant de la société et crée quatre comptes de prêt, un journal
dédié et un type de prêt de démonstration. Cette fonction est réservée à la
localisation marocaine et aux tests/développements.

En production, un administrateur Odoo ou un utilisateur Comptabilité doit
configurer un plan comptable et un journal approuvés pour le pays, puis les
associer à un type de prêt. N'utilisez pas les comptes provisoires `999101` à
`999104` dans les états financiers.

Le rôle Comptable des prêts peut comptabiliser les écritures depuis le flux de
travail des prêts, sans accéder aux écrans de l'application Comptabilité. Pour
utiliser l'application :

1. Attribuez les groupes appropriés dans **Paramètres → Utilisateurs et
   sociétés → Utilisateurs** :
   - **Loan Manager** crée et suit les prêts.
   - **Loan Approver** approuve ou rejette les demandes.
   - **Loan Accountant** enregistre les déblocages et comptabilise les paiements.
   - **Loan Auditor** dispose d'un accès en lecture seule.
   - **Loan User** dispose d'un accès en lecture seule.
2. Utilisez **Initialize Demo Accounting** dans une base de test, ou configurez
   un type de prêt avec des comptes validés par le service comptable en production.

### Utilisation de l'application

Ouvrez l'application **Loans** depuis le lanceur Odoo. Le déroulement courant
est le suivant :

1. Un gestionnaire crée un prêt et renseigne son sens, la contrepartie, le type,
   le principal, les dates et les conditions, puis sélectionne **Soumettre pour
   approbation** (Submit for Approval).
2. Un approbateur sélectionne **Approuver** (Approve) ou **Rejeter** (Reject).
   Après approbation, le prêt reste **À approuver** (To Approve) en attendant le
   contrat et le déblocage.
3. Joignez le contrat signé au prêt.
4. Un comptable des prêts sélectionne **Enregistrer le déblocage** (Register
   Disbursement). Odoo génère l'échéancier (sauf s'il est personnalisé),
   comptabilise l'écriture correspondant au sens du prêt et passe le prêt à
   l'état **Actif** (Active).
5. Le comptable des prêts utilise **Enregistrer un paiement** (Register Payment)
   pour enregistrer un paiement sur une échéance et comptabiliser son écriture.
6. Un gestionnaire clôture le prêt lorsque le principal restant est nul et que
   toutes les échéances sont payées.

La tâche planifiée quotidienne marque les prêts en retard lorsqu'une échéance
est passée. L'échéancier imprimable est accessible depuis le menu **Imprimer**
(Print) du prêt.

### Mise à niveau du module après une modification du code

Arrêtez le service Web pour éviter que deux processus Odoo ne mettent à jour la
même base, exécutez la mise à niveau, puis redémarrez le service :

```powershell
docker compose stop web
docker compose run --rm web odoo -d <nom_de_la_base> -u loan_management --stop-after-init
docker compose start web
```

Remplacez `<nom_de_la_base>` par le nom de la base créée précédemment. Le code
source du module est visible dans le conteneur grâce au volume
`./addons:/mnt/extra-addons`.

## Tests

### Vérification d'installation

La commande suivante crée une base distincte et y installe le module. Vérifiez
d'abord que PostgreSQL est démarré (`docker compose up -d db`).

```powershell
docker compose run --rm web odoo -d loan_test -i loan_management --stop-after-init
```

Démarrez le service Web et ouvrez cette nouvelle base depuis Odoo :

```powershell
docker compose up -d
```

Cette opération vérifie le chargement du module et l'installation des fichiers
XML et des données. Le dépôt ne contient pas actuellement de suite automatisée
de tests Python; utilisez le scénario manuel ci-dessous pour vérifier les
fonctions métier.

### Scénario fonctionnel manuel

Dans une base réservée aux tests :

1. En tant que gestionnaire des prêts, ouvrez **Loans → Initialize Demo
   Accounting** et sélectionnez la société de démonstration. Vérifiez que le
   type de prêt Demo apparaît.
2. Créez une contrepartie de test dans Contacts et renseignez son type de
   contrepartie de prêt.
3. En tant que gestionnaire, créez un prêt à taux fixe avec un principal, une
   date de début, une échéance ultérieure et une périodicité mensuelle. Soumettez-le.
4. En tant qu'approbateur, approuvez-le. Revenez au rôle de gestionnaire et
   joignez un contrat signé.
5. En tant que comptable des prêts, enregistrez le déblocage. Vérifiez que le
   prêt est **Actif**, que les lignes d'échéancier existent et qu'une écriture
   comptabilisée est liée.
6. Enregistrez un paiement partiel, puis le solde de l'échéance. Vérifiez la
   mise à jour de l'échéance, du solde restant et des écritures de paiement.
7. Recommencez avec le sens **Prêt accordé** (Lent / Owed to Us). Vérifiez que
   l'avance débite le compte de créance et crédite la banque/le compte de
   trésorerie, puis que les encaissements débitent la banque et créditent le
   principal et les produits d'intérêts.
8. Imprimez l'échéancier et vérifiez que le PDF contient les détails du prêt et
   de ses échéances.

### Arrêt des services et avertissement sur les données

```powershell
docker compose down
```

Cette commande arrête et supprime les conteneurs, mais conserve les volumes
nommés de la base de données et des données Odoo. **N'utilisez pas**
`docker compose down -v` sauf si vous souhaitez supprimer définitivement ces
volumes et toutes les bases/fichiers qu'ils contiennent.

Le fichier Compose actuel contient des identifiants de développement (`odoo` /
`odoo`) et n'est pas sécurisé pour la production. Modifiez les identifiants,
protégez le mot de passe principal Odoo, configurez les sauvegardes et vérifiez
les paramètres d'accès et de sécurité avant d'utiliser des données financières réelles.

## Documentation technique

La documentation d'architecture, des modèles, du workflow, de la comptabilité,
de l'installation et des limites est disponible dans
[`docs/loan-management/TECHNICAL_DOCUMENTATION.tex`](./docs/loan-management/TECHNICAL_DOCUMENTATION.tex).
Compilez-la en PDF avec `pdflatex docs/loan-management/TECHNICAL_DOCUMENTATION.tex`
(exécutez deux fois si les références croisées doivent être actualisées).

Les autres documents du projet se trouvent dans
[`docs/loan-management/`](./docs/loan-management/README.md) : diagramme BPMN 2.0,
référence complète des modèles/champs/méthodes, spécifications du projet et guide
des interfaces et d'utilisation.
