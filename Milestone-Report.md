This milestone focuses on establishing the foundational components of project The Hive, including requirements, initial architectural decisions, deployment configurations and the creation of early prototypes. This report points out project’s technical accomplishments as well as the developer’s self-evaluation and reflections.

# Completed Features
Django project structure created for backend and React initialized for frontend structure and
connected to backend API. PostgreSQL database integrated into the project as data storage
system, configured through Docker Compose and connected to the Django ORM.
User, Post, Profile models are created in the database.
User registration and login, view, create and edit post workflows are implemented and
running end-to-end across the backend, frontend and PostgreSQL database, deployed and
functioning successfully within the Dockerized environment.
Environment variables (.env) structured and basic local build processes are tested.

# Requirements
For this initial milestone, the requirements centered on establishing the core Minimum Viable
Product (MVP) features for "The Hive.
" The primary objective was to implement a complete,
end-to-end user flow, enabling users to register, log in, and create the platform's primary
content—
'offers' and 'needs' posts. Successfully completed "must-have" functional
requirements include comprehensive User Management, allowing new users to sign up and
existing users to sign in securely, with authorization checks restricting content creation to
authenticated users. Furthermore, core Post Management workflows were implemented,
enabling users to create, view, and edit their own posts, which forms the basis of the offer
and need system. To support this, the foundational data models for User, Post, and Profile
were successfully defined. Features postponed to the final milestone include detailed user
profile viewing, user-to-user chat and negotiation workflows, a community forum, and
advanced admin moderation features. All of these defined requirements, both completed and
postponed, are formally documented in the project's official IEEE formatted SRS Document .

# Configuration Management
Git repository created as “SWE573_term_project” with main branch and feature branches.
Repository structure designed as
/backend
/frontend
/.env
/docker-compose.yml
/gitignore
Secrets isolated via .env and excluded from Git.
nginx.conf file is configured to perform several distinct and vital tasks simultaneously. This
configuration file inspects incoming user requests and serves static React files extremely
fast. At the same time, it acts as a reverse proxy by securely forwarding dynamic backend
requests to the Django application.
With the docker-compose.yml file, all components of the project (React, Django,
PostgreSQL, etc.) were defined and organized in one place. This file specifies which Docker
image each service will use, which ports will be exposed, and which environment variables
(such as passwords) are required. It also automatically creates a private network between
these services so they can communicate with each other seamlessly.
As a result, this file allows the entire complex system to be started, stopped, and managed
consistently with a single command, such as docker compose up.
Within this file, the backend, frontend, db, and nginx services are defined. It declares which
images will be used, through which ports the containers will be exposed, the secret
information passed through environment variables, and the volumes that ensure data
persistence even if containers are removed. In addition to this orchestration, it also provides
the networking layer that connects all services together and brings the entire system up with
the “docker compose up” command.
The deployment process was carried out using the Dokploy platform (an open-source
GitHub project).

# Use of AI
After the SRS document was created by me in IEEE format, PlantUML diagrams were
generated using Google Gemini, and these UMLs were then used to design mockup screens
in Figma. Figma Make AI features subsequently produced TSX code for the screen designs.
AI support was used during debugging when converting from TSX format to JSX format.
General AI assistance was also used for debugging during the Django setup, containerizing
with Docker, and especially throughout the deployment process.

# What went well?
The minimum requirements are accomplished for the first milestone. A deployed project was
submitted in which users can register and log in, create posts, and interact with a fully
functioning user interface. Although I had no prior experience with Python, I was able to
understand the general structure and successfully implement basic CRUD operations in the
backend (with AI assistance). Thanks to the Django framework, setting up the authentication
system was extremely fast, and being able to view database tables directly in the
administration panel made development easier.
Since I already had frontend experience, using React accelerated the overall project
development process. With Docker Compose, instead of trying to run each application
separately, centralized management became possible, and the deployment phase was much
faster compared to other methods.

# What went wrong?
The stage where I had to debug the most was the deployment process. Despite making
many attempts on Vercel and Render, I was unable to complete the deployment. I was only
able to deploy the project after extensive effort using the Dokploy platform. Because I had to
work on deployment continuously during the two days before the demo presentations, I was
not able to implement the map integration, profile and chat pages. After several trials, some
unnecessary files were generated in the repository, and additional time was needed to clean
them up as well.

# What would I do differently?
To meet the deadline, instead of keeping the code only on my local machine and trying to
focus on many things at once, I could have performed more frequent merge operations. If I
had managed my time better, I would have been able to allocate time for unit tests as well,
but it wasn’t possible.