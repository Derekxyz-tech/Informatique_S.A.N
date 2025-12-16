# SchoolBar - Application de Réservation

Application web complète de réservation pour le bar d'une école, développée avec FastAPI (backend) et React + TypeScript (frontend).

## 🚀 Installation et Lancement

### Prérequis
- Python 3.8+
- Node.js 16+
- npm ou yarn

### Backend (FastAPI)

1. Installer les dépendances :
```bash
cd backend
pip install -r requirements.txt
```

2. Lancer le serveur :
```bash
uvicorn main:app --reload
```

Le serveur sera accessible sur `http://localhost:8000`
- API : `http://localhost:8000`
- Documentation Swagger : `http://localhost:8000/docs`

### Frontend (React + TypeScript)

1. Installer les dépendances :
```bash
cd frontend
npm install
```

2. Lancer l'application :
```bash
npm start
```

L'application sera accessible sur `http://localhost:3000`

## 📋 Fonctionnalités

### Backend
- **GET /articles** : Liste tous les articles disponibles
- **POST /reservations** : Crée une nouvelle réservation avec calcul automatique du total
- **GET /reservations** : Liste toutes les réservations
- **PATCH /reservations/{id}/approuver** : Approuve une réservation

### Frontend
- **Page Réserver** : Formulaire de réservation avec sélection d'articles
- **Page Mes Réservations** : Historique des réservations de l'utilisateur
- **Page Administration** : Gestion et validation des réservations

## 🗄️ Base de données

La base de données SQLite (`bar.db`) est créée automatiquement au premier lancement avec :
- Table `articles` : 12 articles pré-configurés (boissons, repas, snacks)
- Table `reservations` : Stockage des réservations avec statut (EN_COURS, APPROUVEE)

## 🛠️ Détails de l’implémentation (fichier par fichier)

Cette section décrit, dans un langage simple, comment chaque fichier important du projet a été construit. L’objectif est de permettre à un étudiant de niveau S3 d’expliquer clairement son travail devant un enseignant.

### 🔹 Backend – `backend/`

#### 1️⃣ `main.py`

- **Création de l’application FastAPI**  
  - Le fichier commence par importer `FastAPI` et crée une instance d’application (souvent `app = FastAPI()`).  
  - Cette instance est le point d’entrée de tout le backend : toutes les routes (`GET`, `POST`, `PATCH`, etc.) sont déclarées à partir de cet objet.

- **Configuration des middlewares (CORS)**  
  - Un middleware CORS est ajouté pour autoriser les appels du frontend React (port 3000) vers l’API FastAPI (port 8000).  
  - On y précise : les origines autorisées, les méthodes HTTP autorisées et les en-têtes acceptés.  
  - Sans ce middleware, le navigateur bloquerait les requêtes AJAX venant du frontend.

- **Connexion à la base de données SQLite (`bar.db`)**  
  - Le fichier configure SQLAlchemy avec une URL de base de données pointant vers `bar.db`.  
  - Un `engine` est créé pour communiquer avec le fichier SQLite.  
  - Un `SessionLocal` est défini pour ouvrir des sessions de base de données dans chaque requête.  
  - Une dépendance `get_db()` est mise en place pour injecter proprement une session dans chaque route, puis la fermer après utilisation.

- **Définition des modèles de données (articles, réservations)**  
  - Des classes de modèle SQLAlchemy représentent les tables :  
    - `Article` avec, par exemple : `id`, `nom_article`, `prix_unitaire`.  
    - `Reservation` avec : `id`, `nom`, `prenom`, `classe`, `date_reservation`, `jour_prevu`, `total_a_payer`, `statut`, `details_commande`.  
  - Ces classes héritent d’une base déclarative et décrivent la structure exacte des tables.

- **Création automatique des tables au démarrage**  
  - Une instruction comme `Base.metadata.create_all(bind=engine)` est appelée.  
  - Elle demande à SQLAlchemy de créer les tables physiques dans `bar.db` si elles n’existent pas encore.  
  - Ainsi, l’enseignant n’a pas besoin d’exécuter manuellement des scripts SQL de création.

- **Initialisation des articles par défaut (12 articles)**  
  - Une fonction d’initialisation vérifie si la table `articles` est vide.  
  - Si c’est le cas, elle insère une liste de 12 articles (boissons, snacks, repas) avec leurs prix.  
  - Cette étape garantit qu’au premier lancement, la carte du bar est déjà remplie.

- **Gestion des statuts de réservation (`EN_COURS`, `APPROUVEE`)**  
  - Une énumération (Enum) définit les valeurs possibles du statut.  
  - Dans la base, chaque réservation a un champ `statut` qui prend l’une de ces valeurs.  
  - Cela permet de suivre l’évolution d’une commande (créée, payée/validée).

- **Logique métier principale**
  - **Récupération des articles** (`GET /articles`)  
    - La route ouvre une session DB, récupère tous les enregistrements de la table `Article` et les renvoie sous forme de liste JSON.  
    - Le frontend utilise cette route pour afficher la carte.
  - **Création d’une réservation** (`POST /reservations`)  
    - Le backend reçoit le corps JSON avec le nom, prénom, classe, date et la liste d’articles choisis (id + quantité).  
    - Les entrées sont validées (champs obligatoires, quantités > 0, au moins un article).  
  - **Calcul automatique du total**  
    - Pour chaque article commandé, l’API va chercher son prix unitaire dans la base (`Article`).  
    - Elle multiplie le prix par la quantité, additionne tous les sous-totaux et stocke le total final dans `total_a_payer`.  
  - **Stockage des détails de la commande**  
    - Pour chaque ligne, une chaîne de type `\"2x Jus d'Orange Bio (5.00€)\"` est générée.  
    - Toutes ces chaînes sont concatenées avec ` | ` dans `details_commande`.  
    - Cela permet d’avoir un résumé lisible de la commande, exploité ensuite par le frontend.
  - **Validation (approbation) d’une réservation** (`PATCH /reservations/{id}/approuver`)  
    - La route recherche la réservation par son `id`.  
    - Si elle existe, son `statut` est mis à jour à `APPROUVEE` et la modification est enregistrée dans la base.  
    - Cette action est déclenchée depuis l’interface d’administration après paiement.

- **Swagger (/docs) pour les tests API**  
  - FastAPI génère automatiquement une documentation interactive Swagger disponible sur `/docs`.  
  - L’étudiant peut y tester toutes les routes (GET, POST, PATCH) sans passer par le frontend.  
  - C’est très utile en phase de développement et aussi comme preuve de bon fonctionnement pour un examinateur.

#### 2️⃣ `requirements.txt`

- Le fichier liste toutes les dépendances Python nécessaires au backend.  
- **FastAPI** : framework principal pour construire l’API (déclaration des routes, validation des données, génération de Swagger).  
- **Uvicorn** : serveur ASGI léger pour exécuter l’application FastAPI en local.  
- **SQLAlchemy** : ORM qui simplifie les interactions avec SQLite (création de modèles, requêtes, gestion de sessions).  
- **Pydantic** : utilisé indirectement par FastAPI pour définir les schémas de données (modèles de requête et de réponse).  
- D’autres bibliothèques peuvent être présentes (CORS, etc.) pour gérer les middlewares et la sécurité minimale.  
- Sans ce fichier, il serait difficile de recréer exactement le même environnement backend sur un autre poste.

### 🔹 Frontend – `frontend/`

#### 3️⃣ `src/App.tsx`

- **Structure générale de l’application React**  
  - `App.tsx` est le composant principal qui contient tout le rendu de l’interface.  
  - Il gère la barre de navigation en haut (onglets) et affiche une page différente selon l’onglet actif.

- **Organisation des pages**  
  - **Onglet “Réserver”** :  
    - Affiche le hero (texte de présentation) puis deux grandes parties :  
      - Formulaire “Vos Informations” (nom, prénom, classe, date de retrait).  
      - Carte des articles avec les boutons pour ajouter au panier, et un résumé du panier en dessous.  
  - **Onglet “Mes Réservations”** :  
    - Liste les réservations existantes, avec les détails produits et le total, formatés proprement.  
  - **Onglet “Administration”** :  
    - Affiche des statistiques (nombre de commandes du jour, chiffre d’affaires estimé, total d’articles vendus).  
    - Présente la liste des réservations avec un bouton “Approuver” pour valider le paiement.

- **Utilisation de TypeScript pour la sécurité des données**  
  - Des interfaces (`Article`, `Reservation`, etc.) définissent la forme exacte des données reçues du backend.  
  - Les hooks d’état (`useState`) utilisent ces types pour éviter les erreurs (par exemple, accéder à une propriété qui n’existe pas).  
  - Cela montre une bonne pratique de développement front-end moderne.

- **Gestion des états (useState, useEffect)**  
  - `useState` est utilisé pour mémoriser :  
    - Les champs du formulaire (nom, prénom, classe, date).  
    - La liste des articles, les quantités choisies et le total à payer.  
    - Les réservations chargées depuis l’API.  
  - `useEffect` sert à :  
    - Recalculer le total dès qu’une quantité ou la liste des articles change.  
    - Recharger les réservations quand l’utilisateur change d’onglet (Réservations / Administration).

- **Appels à l’API FastAPI**  
  - **Chargement des articles** : appel `GET /articles` au clic sur le bouton “Charger les articles”.  
  - **Envoi d’une réservation** :  
    - Construction d’un tableau d’objets `{ article_id, quantite }` à partir des quantités choisies.  
    - Envoi d’une requête `POST /reservations` avec toutes les informations de l’élève.  
  - **Récupération des réservations** : `GET /reservations` pour remplir l’historique et la partie administration.  
  - **Approbation d’une réservation** : `PATCH /reservations/{id}/approuver` déclenché par un bouton dans l’interface admin.

- **Gestion des formulaires utilisateur**  
  - Chaque champ du formulaire est lié à un état (`value` + `onChange`).  
  - Avant d’envoyer la réservation, le code vérifie que tous les champs obligatoires sont remplis et qu’au moins un article est sélectionné.  
  - En cas d’oubli, un message d’alerte informe l’utilisateur.

- **Calcul et affichage du total**  
  - Le total est recalculé automatiquement dès qu’une quantité change.  
  - Le montant total est affiché dans la carte “Votre Panier” en gourdes (gdes).  
  - Les lignes du panier détaillent aussi le prix de chaque article multiplié par sa quantité.

- **Affichage des messages de confirmation**  
  - Après un `POST /reservations` réussi, l’API renvoie un message de confirmation.  
  - Ce message est stocké dans un état (`messageConfirmation`) et affiché sous le bouton de confirmation.  
  - Cela rassure l’utilisateur sur la bonne prise en compte de sa commande.

- **Séparation entre logique et affichage**  
  - La partie logique (gestion des états, calculs, appels API) est regroupée en haut du composant.  
  - Le JSX en dessous se concentre sur la structure visuelle (sections, cartes, boutons).  
  - Cette séparation rend le code plus lisible pour un correcteur.

#### 4️⃣ `src/index.tsx`

- Sert de **point d’entrée** du frontend.  
- Crée la racine React (`ReactDOM.createRoot`) en ciblant l’élément HTML `root` du fichier `public/index.html`.  
- Monte le composant principal `App` dans le DOM, ce qui affiche toute l’interface.  
- Active le mode strict de React pour aider à détecter des erreurs potentielles en développement.

#### 5️⃣ `App.css` et `index.css`

- **Rôle global du CSS**  
  - `index.css` gère les styles généraux (reset, police, couleurs de fond globales).  
  - `App.css` contient les styles détaillés de l’application : header, hero, formulaire, cartes, panier, pages de réservations et d’administration.

- **Couleurs du projet**  
  - Palette centrée sur des oranges chaleureux et des verts dynamiques pour rappeler l’univers d’un bar/cafétéria.  
  - Les boutons importants (réserver, approuver) utilisent ces couleurs pour guider l’œil de l’utilisateur.

- **Approche responsive**  
  - Des media queries adaptent la mise en page sur les écrans plus petits :  
    - Passage des grilles en une seule colonne.  
    - Réorganisation du formulaire et du panier pour rester lisibles sur mobile.  
  - L’étudiant montre ainsi qu’il tient compte des différents supports (PC, tablette, smartphone).

- **Lisibilité et simplicité**  
  - Marges, paddings et ombres sont utilisés pour bien séparer les sections.  
  - Les titres, sous-titres et textes secondaires sont hiérarchisés avec des tailles et couleurs différentes.  
  - Les boutons sont larges, bien contrastés et clairement étiquetés.

#### 6️⃣ `package.json`

- **Rôle général**  
  - Fichier central de configuration pour la partie frontend gérée par `npm`.  
  - Il décrit le nom du projet, sa version, ses dépendances et les scripts disponibles.

- **Scripts principaux**  
  - `start` : lance le serveur de développement React sur `http://localhost:3000`.  
  - `build` : prépare une version optimisée pour la mise en production.  
  - `test` : lance la suite de tests (si définie).  
  - Ces scripts sont exécutés avec `npm run <script>`.

- **Dépendances principales**  
  - `react`, `react-dom` : cœur du framework frontend.  
  - `react-scripts` : configuration prête à l’emploi de Create React App.  
  - `typescript`, `@types/react`, `@types/react-dom` : ajout du typage statique à React.  
  - `react-icons` : bibliothèque d’icônes modernes utilisée pour le header et le panier.

- **Rôle de npm**  
  - `npm` installe automatiquement toutes les bibliothèques nécessaires à partir de `package.json`.  
  - Il garantit que tous les développeurs/étudiants utilisent exactement les mêmes versions de dépendances.

### 🎓 Bilan pédagogique

Ce projet SchoolBar montre une maîtrise complète du **développement full-stack** : le backend FastAPI expose une API propre, documentée et connectée à une base SQLite, tandis que le frontend React + TypeScript consomme cette API pour offrir une interface moderne et ergonomique. Les deux couches communiquent via des requêtes HTTP claires (GET, POST, PATCH), démontrant la compréhension des échanges client–serveur. La base de données est pensée pour stocker à la fois les articles et l’historique des réservations, conformément au cahier des charges. Enfin, le respect d’une structure de projet lisible, d’un typage strict et d’un design cohérent montre la capacité de l’étudiant à mener un projet académique de bout en bout, depuis la conception jusqu’à la démonstration devant un jury.

## 🎨 Design

L'interface suit un design moderne avec :
- Couleurs principales : Orange (#ff6b35) et Vert (#4caf50)
- Design responsive
- Interface intuitive et claire

## 📝 Notes

- Le paiement se fait directement au bar lors du retrait
- Les réservations sont créées avec le statut "EN_COURS"
- L'administration peut approuver les réservations après paiement

