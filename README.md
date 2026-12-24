# Module jt_vulnerability — Sécurité produits JamalsTech

Module Odoo 19 Community de suivi des vulnérabilités d'un composant jusqu'à la
correction des appareils sérialisés livrés aux clients. Les libellés, menus,
notifications et le bulletin PDF sont en français.

Le rapport de conception et de déploiement est disponible dans
[`docs/jt_vulnerability/rapport.md`](./docs/jt_vulnerability/rapport.md).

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

