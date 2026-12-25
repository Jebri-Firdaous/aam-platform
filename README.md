<p align="center"><img src="docs/readme/00-entete.png" width="900" alt="Africa Acumen Management (AAM) : plateforme web"></p>

<p align="center"><img src="docs/readme/01-perimetre.png" width="900" alt="Périmètre"></p>

<p align="center"><img src="docs/readme/02-stack.png" width="900" alt="Stack"></p>

<p align="center"><img src="docs/readme/03-structure.png" width="900" alt="Structure"></p>

<details><summary>Copier le code</summary>

```text
aam-platform/
├── apps/
│   ├── web/                  # Next.js
│   │   └── src/
│   │       ├── app/[locale]/
│   │       │   ├── (public)/     # vitrine
│   │       │   ├── (auth)/       # connexion, inscription
│   │       │   ├── client/       # espace client
│   │       │   └── admin/        # back-office
│   │       ├── components/
│   │       ├── features/         # un dossier par domaine
│   │       ├── lib/              # client API, schémas Zod
│   │       └── messages/         # fr.json, en.json
│   └── api/                  # Spring Boot
│       └── src/main/
│           ├── java/             # un package par domaine
│           └── resources/db/migration/   # scripts Flyway
├── infra/                    # Docker Compose, reverse proxy, sauvegardes
├── docs/                     # maquette de référence, décisions techniques
├── .github/workflows/        # CI et déploiement
├── .env.example
└── README.md
```

</details>

<p align="center"><img src="docs/readme/04-charte.png" width="900" alt="Charte graphique"></p>

<details><summary>Copier le code</summary>

```css
:root {
  --aam-violet: #7c3aed;  --aam-lavande: #a78bfa;
  --aam-navy: #0b1240;    --aam-profond: #4c1d95;
  --aam-texte: #5b6283;   --aam-filet: #e9ecf8;  --aam-fond: #f7f8fd;
  --aam-grad: linear-gradient(90deg, #7c3aed, #a78bfa);
  --r-bouton: 10px; --r-carte: 20px; --r-bloc: 24px; --r-pill: 999px;
}
```

</details>

<p align="center"><img src="docs/readme/05-domaines.png" width="900" alt="Domaines métier"></p>

<p align="center"><img src="docs/readme/06-roles.png" width="900" alt="Rôles"></p>

<p align="center"><img src="docs/readme/07-routes.png" width="900" alt="Routes principales"></p>

<details><summary>Copier le code</summary>

```text
/{fr|en}
/{fr|en}/services      /{fr|en}/services/[slug]
/{fr|en}/courses       /{fr|en}/courses/[slug]
/{fr|en}/experts       /{fr|en}/experts/[slug]
/{fr|en}/contact       /{fr|en}/book-meeting
/{fr|en}/client        /{fr|en}/admin
```

</details>

<p align="center"><img src="docs/readme/08-demarrage.png" width="900" alt="Démarrage local"></p>

<details><summary>Copier le code</summary>

```bash
cp .env.example .env
docker compose -f infra/docker-compose.dev.yml up -d   # PostgreSQL

# API : http://localhost:8080
cd apps/api && ./mvnw spring-boot:run

# Web : http://localhost:3000 (autre terminal)
cd apps/web && pnpm install && pnpm dev
```

</details>

<p align="center"><img src="docs/readme/09-variables.png" width="900" alt="Variables d’environnement"></p>

<p align="center"><img src="docs/readme/10-securite.png" width="900" alt="Sécurité et données personnelles"></p>

<p align="center"><img src="docs/readme/11-feuille-de-route.png" width="900" alt="Feuille de route"></p>

<p align="center"><img src="docs/readme/12-contribution.png" width="900" alt="Contribution"></p>

<p align="center"><img src="docs/readme/13-licence.png" width="900" alt="Licence"></p>

<details><summary>Version texte (recherche et accessibilité)</summary>

```text
Plateforme web 
Africa Acumen Management (AAM) 
 
Plateforme de conseil, de formation et de mise en relation d’Africa Acumen Management : site vitrine bilingue, espace client et back-office. 
Exploitée par Abdelmalek Acumen Management SARL. 
État du projet : démarrage. Ce README décrit l’architecture cible ; le code reste à initialiser.

Périmètre 
Espace : Contenu
Public : Accueil, services (25), formations (12), experts (37), contact, prise de rendez-vous, pages légales
Client : Vue d’ensemble, services, formations, réunions, documents, messages, profil
Admin : Tableau de bord, clients, experts, formations, services, événements, réunions, messages, documents, paramètres
Langues : français et anglais.

Stack 
Couche : Technologies
Frontend : Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui, React Hook Form, Zod
Backend : Spring Boot, Java 21, Spring Security, Spring Data JPA, Flyway
Base de données : PostgreSQL
Déploiement : Docker, GitHub Actions, VPS

Structure

Charte graphique 
Élément : Règle
Police : Plus Jakarta Sans (400, 600, 700, 800) ; repli Segoe UI, system-ui, sans-serif
Couleurs principales : Violet #7c3aed, lavande #a78bfa, navy #0b1240, violet profond #4c1d95
Texte et fonds : Texte #5b6283, filet #e9ecf8, fond #f7f8fd
Dégradé d’action : 90°, #7c3aed vers #a78bfa
Rayons : Bouton 10 px, carte 20 px, bloc 24 px, pilule 999 px
Responsive : Mobile ≤ 560 px, tablette 561 à 900 px, portable 901 à 1100 px, bureau > 1100 px

Domaines métier 
auth 
users 
companies 
services 
courses 
experts 
events 
meetings 
requests 
documents 
messages

Rôles 
Rôle : Accès
ADMIN : Back-office complet
CLIENT : Espace entreprise
CONSULTANT : Profil expert et missions (à préciser)
TALENT : Profil et formations (à préciser)

Routes principales 
L’API est exposée sous /api/v1.

Démarrage local 
Après initialisation du code. Prérequis : Node.js LTS, pnpm, JDK 21, Docker.

Variables d’environnement 
Variable : Rôle
POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD : Base de données
SPRING_DATASOURCE_URL : Connexion JDBC
API_INTERNAL_URL : Adresse de l’API vue par Next.js
MAIL_HOST, MAIL_PORT, MAIL_USERNAME, MAIL_PASSWORD : Envoi des e-mails
GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET : Connexion Google
LINKEDIN_CLIENT_ID, LINKEDIN_CLIENT_SECRET : Connexion LinkedIn
Aucun secret ne doit être versionné.

Sécurité et données personnelles 
Session par cookie HttpOnly, Secure, SameSite, avec protection CSRF. 
Mots de passe hachés (BCrypt ou Argon2). 
Autorisations vérifiées côté API. 
Documents clients hors du dossier public, téléchargement contrôlé. 
Photos et CV d’experts publiés uniquement avec leur accord.

Feuille de route 
Étape : Contenu
0. Socle : Monorepo, Docker Compose, CI, charte graphique
1. Vitrine : Pages publiques FR/EN, SEO, contact et rendez-vous avec envoi réel
2. Catalogue : Services, formations et experts en base, administrables
3. Comptes : Inscription, connexion, rôles, mot de passe oublié
4. Espace client : Demandes, réunions, documents, messages
5. Production : VPS, HTTPS, sauvegardes, supervision, redirections

Contribution 
Branches : main (production), feature/*, fix/* 
Commits : Conventional Commits (https://www.conventionalcommits.org/) 
Fusion par pull request, CI au vert

Licence 
Code propriétaire. Tous droits réservés.
```

</details>
