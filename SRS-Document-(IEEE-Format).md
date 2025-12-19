# Software Requirements Specification (SRS)
**Project:** The Hive: A Community-Oriented Service Offering Platform 
**Version:**   
**Date:** 14.10.2025  
**Prepared by:** Rumeysa Akgün İleri 
---
## 1. Introduction
### 1.1 Purpose
The purpose of this Software Requirements Specification (SRS) is to define the functional and non-functional requirements of The Hive: A Community-Oriented Service Offering Platform.
This document serves as a reference for developers, testers, designers, and stakeholders involved in the design, implementation, and evaluation of the system. It ensures a shared understanding of the system’s objectives, behaviors, and constraints.
### 1.2 Scope
The Hive is a virtual, open-source, community-oriented web application designed to facilitate the non-monetary exchange of services, fostering a culture of mutual support and creative contribution.
The system's main objectives are:
* To provide an interactive Service Map for posting and discovering service "Offers" and "Needs."
* To implement a TimeBank system for fair, hour-based reciprocity.
* To host Community Forums for discussion and collective activity.
* To provide an Admin Panel for community oversight and safety.
* To create a user reputation score system with ratings.
The system will NOT include:
* Any direct or indirect monetary transactions.
* External payment gateway integration.
### 1.3 Definitions, Acronyms, and Abbreviations
* **Service Map**: Interactive map displaying user offers and needs.
* **Offer**: A service a user is willing to provide.
* **Need**: A service request posted by a user.
* **TimeBank Hour**: The unit of value in the platform; one hour of service exchange.
* **Semantic Tag**: A keyword describing the category of a post (e.g., tutoring, cooking).
* **Admin**: A user with administrative privileges for community oversight.
* **User**: Any registered community member participating in offers, needs or forums.
* **Provider**: User who offers a service.
* **Receiver**: User who needs a service.
* **Proposal**: A service request sent from receiver(if its an Offer) or provider(if its a Need).
* **Handshake**: It occurs when the service provider and the service recipient reach mutual agreement on a proposal.
### 1.4 References
* IEEE Std 830-1998 – IEEE Recommended Practice for Software Requirements Specifications
* Wikidata Action API Documentation: https://www.mediawiki.org/wiki/API:Action_API
* Django REST Framework Documentation https://www.django-rest-framework.org/ 
* Python Django Documentation: https://djangogirls.org/en/
* PostgreSQL Documentation: https://www.postgresql.org/docs 
* OpenStreetMap API: https://nominatim.openstreetmap.org/search 
* Docker Compose Documentation: https://docs.docker.com/compose/ 
* Deployment Documentation: https://docs.dokploy.com/docs/core/installation

### 1.5 Overview
The remainder of this document is organized into two main sections: Overall Description (Section 2), which provides a high-level view of the product, its context, and its users, Specific Requirements (Section 3), which details the functional, external interface, and non-functional requirements necessary for system development and last section (Section 4) provides appendices, including a glossary and supporting visuals. 
## 2. Overall Description
### 2.1 Product Perspective
The Hive is a standalone web application accessible via standard web browsers. It will operate as an independent platform with a focus on a responsive front-end design. It relies on third-party map services (e.g., OpenStreetMap) for the geographic representation of services. 
The system integrates:
* A React-based front-end for dynamic rendering and responsiveness
* A RESTful back-end API for managing users, posts, and TimeBank transactions
* A database indexed by tags and location for fast querying
* Integration with map services such as OpenStreetMap 

### 2.2 Product Functions
* **Service Mapping**: Managing offers and needs on the interactive map and allowing users to create posts, search by tags and filter the offers/needs. 
* **User Interaction**: Providing chat for one-to-one negotiation between users through messaging interface and post comments. 
* **Timebank Exchange Management**: Implementing the Timebank system to track and manage hour-based value exchange, balance and transactions
* **Community Interaction**: Providing community forums for collaboration and discussion.
* **Oversight**: Monitoring community health from an admin panel.
* **Authentication & Authorization**: Managing user sign-up, verification, login and access controls.
* **Rating/Review System**: Allows users to rate each other after receiving or providing any service.
### 2.3 User Characteristics
* **Guest**: Unregistered user who can not browse posts.
* **User**: Registered user who offers and requests services. Users can create/edit posts, search/filter offers and needs, Chat with other users to negotiate, exchange TimeBank, create forum posts. 
* **Admin**: Moderator who monitors the platform for safety and system health. Admins can view posts, transactions, and access admin panel
* **Super Admin:** Higher level moderator with elevated privileges for managing system level issues (database, major technical support). Super admin can manage system issues.
### 2.4 Constraints
**Design and Architecture Constraints**
* The system must operate as a responsive web platform.
* The frontend interface shall be built using React.
* All data communication must use HTTPS.
* User passwords must be hashed.
* User interface design shall be user-friendly.
* Admins cannot block abusive profiles, instead, admin can hide posts or send warnings.
* Anonymous profiles are supported for privacy.
* TimeBank system shall not allow users to donate or transfer credit hour to others.
* Users must receive a service when they reach out to 10 TimeBank hours to encourage contribution.
* Map integration depends on external APIs (OpenStreetMap).

**Functional Constraints**
* The system assigns 3 timebank hours to each newly registered user
* Admins cannot block abusive profiles, instead, admin can hide posts or comments.
* Users must receive a service when they reach out to 10 TimeBank hours to encourage contribution.
* Both provider and receiver have to approve that service is completed to Timebank hours exchange.
* Review system is implemented for building trust and creating the suitable connection for next handshakes.

### 2.5 Assumptions and Dependencies
* **Assumption** Users voluntarily share approximate location.
* **Assumption** Users are expected to behave appropriately up to Community Rules.
* **Assumption** Valid email address is available for identity verification during sign up.
* **Assumption** Admins will be active to observe safety of the platform.
* **Dependency** The system depends on a third party APIs for the Service Map.
* **Dependency** The system depends on the WikiData API for a solution capable of searching by semantic tags.
* **Dependency** The system depends on a deployed environment on dokploy servers.

## 3. Specific Requirements
### 3.1 Functional Requirements

**User Management**
* UM-1. The system shall allow account creation and register using valid email address.
* UM-2. The system shall allow registered users to view and edit their personal information on their profile pages such as name, email, location, biography, interested tags.
* UM-3. The system shall give 3 hours TimeBank credit for every new registered user.
* UM-4. The system shall allow users to view their TimeBank transactions.
* UM-5. A User shall be able to view other user's contributions, and tags used on the User Profile, rated service points.

**Service Map**
* SM-1. The system shall display an interactive Service Map showing all active Offers and Needs to all registered users.
* SM-2. The system shall allow filtering posts by given location, tag, service name or post owners username
* SM-3. The system shall display new created Offers or Needs on Service Map.

**Offers and Needs**
* ON-1. A User shall be able to create a new post (Offer/Need) that includes a title, description, at least one tag, estimated duration (in hours), and a user-defined location/region.
A User shall be able to edit, update, and delete only their own posts.
* ON-2. A User shall be able to use a private, one-to-one chat interface to view message/negotiation history with another user.
* ON-3. A User shall be able to utilize a negotiation mechanism (e.g., a time-boxed deal proposal) to formalize an exchange agreement with another user.

**Semantic Tags**
* ST-1. The System shall require a User to include at least one semantic tag from WikiData API's (e.g., tutoring, cooking) when creating a post.
* ST-2.A User shall be able to view semantic tags displayed as filterable elements in the search interface and on the Service Map.

**TimeBank System**
* TS-1. Both the Provider and the Receiver shall be able to approve a service as completed via a confirmation system to trigger the TimeBank transaction.
* TS-2. The system shall process TimeBank transactions only in one-hour units and shall not allow fractional usages such as half-hour transactions.
* TS-3. The System shall automatically credit each new User with an initial TimeBank balance of 3 hours upon successful sign-up.
* TS-4. The System shall automatically update the TimeBank balance by subtracting hours from the Receiver and adding the same hours to the Provider upon mutual confirmation of service completion.
* TS-5. A User shall be able to view their complete transaction history, showing all earned and spent TimeBank hours.
* TS-6. The system shall automatically add the credit amount corresponding to the service duration to the service provider’s TimeBank balance when the completion of a provided service (e.g., dog walking) is mutually confirmed by both parties.
* TS-7. The system shall immediately deduct the corresponding credit amount from the service recipient’s balance and reserve it as “Pending Credit” when a service request is accepted, and upon confirmation of service completion, shall mark this amount as officially spent and transfer it to the service provider.
* TS-8. The system shall not allow to users have less than 0 hours and more than 10 hours TimeBank balance. The given and receiving flow should be balanced.

**Rating & Reviews**
* RR-1. The system shall provide a review interface to both receiver and provider to rate the person who gives/receives service and leave comment, after a service is completed.
* RR-2. The system shall display the ratings in the users’ profile page.
RR-3. The system shall display users’ contributions on their profiles, including hours contributed, completed exchanges, and cancelled services along with the cancellation reason.
* RR-4. The system shall award badges based on users’ rates.
* RR-5. The system shall display badges on users’ profiles.

**Community Forums**
* CF-1. A User shall be able to access general discussion forums- to share ideas, stories, and organize collective activities.
* CF-2. A User shall be able to post new topics, comment on posts, reply to comments, and "like" forum messages within forums.
* CF-3. A User shall be able to create and access online-based services/events (e.g., a virtual cooking class) organized within the community forums.
* CF-4. The System shall automatically send notifications to a User when someone interacts with their post or messages them.
* CF-5. The System shall require a User to verify their identity via email or phone during the sign-up process.

**Admin Dashboard & Community Oversight**
* AD-1. A User shall be able to post warnings against other users for inappropriate behavior, which will be visible to Admins, but shall not be able to directly block or report them.
* AD-2. A User shall be required to digitally acknowledge and sign on to system warnings detailing the community guidelines for behavior.
* AD-3. An Admin shall be able to view all active and completed posts (Offers/Needs) via the Admin Panel to track the overall state of exchanges and activity.
* AD-4. An Admin shall be able to access and view reports via the Admin Panel on key community metrics, including total exchanges, active users, and most-used tags.
* AD-5. An Admin shall be able to view the global TimeBank transaction history across the entire system.
* AD-6. An Admin shall be able to remove or hide posts that violate the stated community guidelines.
* AD-7. A rating system shall exist for both general and category-specific topics.
* AD-8. The system may include a super admin for escalated issues.

### 3.2 External Interface Requirements
#### 3.2.1 User Interfaces
**Main Screens:**
* Welcome page (route: "/")
* Login page (route: "/login")
* Signup page (route: "/register")
* Home Map View page (route: "/home")
* Create/Edit Post page (route: "/post/new" & "/post/edit/:id")
* Post Details page (route: "/post-details/:postId")
* Negotiation/Service Request page (route: "/negotiate/:postId")
* Chat page (route: "/chat")
* Created Proposal view page (route: "/proposal-review/:proposalId")
* Approval page (route: "/approval/:proposalId?")
* Review page (route: "/review/:proposalId")
* User Profile page (route: "/profile/:username")
* My Profile page (route: "/my-profile")
* Community Forum page (route: "/forums")
* Admin Dashboard page (route: "admin-panel")

#### 3.2.3 Software Interfaces
* React.js front-end
* Python-based RESTful API
* OpenStreetMap API for geolocation
* PostgreSQL for data storage

#### 3.2.2 Hardware Interfaces
The system shall be accessible on any device with internet access.
#### 3.2.3 Software Interfaces
* React.js front-end
* Python-based RESTful API
* OpenStreetMap API for geolocation
* PostgreSQL for data storage
* Containerization with Docker compose
#### 3.2.4 Communication Interfaces
* **Communication Protocols:** Data exchange between the client and the server is performed over HTTP/HTTPS using a RESTful architecture, while database connectivity is established through the standard PostgreSQL protocol.
* **Network Ports:** The application uses port 80 (HTTP) for end-user access, port 8000 for internal API communication, and an isolated port 5432 for database access.
* **Data Formats:** JSON is used as the primary format for inter-service data exchange, while image files are transmitted to the server encoded in Base64 format.
* **Network Requirements and Security:** Private Docker bridge networks are used to ensure service security and isolation, and external access is controlled through CORS and CSRF policies.

### 3.3 Non-Functional Requirements
| Category | Requirement |
|-----------|--------------|
| Performance | **API Response Time**: In the production environment, API endpoints (e.g., post listings) shall respond to users in under one second under standard load. **Data Polling Frequency**: To remain up to date without overloading the server, the system shall adhere to the following polling intervals. Incoming proposals: every 60 seconds. Messages: every 20 seconds. Balance updates: every 30 seconds. **Loading Indicators**: During asynchronous data fetching operations, visual feedback indicating that the process is ongoing (e.g., LoadingSpinner) shall be provided to the user. |
| Security | The system shall ensure strong security by enforcing authenticated and authorized access, CSRF protection, atomic and non-negative TimeBank balance transfers, and restricted access to protected routes for unauthenticated users. |
| Usability | **Responsive Design**: The application interface shall be responsive across different screen sizes (mobile, tablet, desktop) using Tailwind CSS (e.g., px-6, md:px-8, lg:px-12 classes). **User Feedback**: Operation successes (e.g., registration) and errors (e.g., login failures) shall be communicated to users through real-time notifications (Toast notifications / Sonner). |
| Reliability | **Error Handling**: The frontend shall gracefully handle errors such as server connection issues or session-related timeouts (timeout – 5000ms) without causing the application to crash. **Data Consistency**: A “Chat” object shall be created only once between the same two users for a given post, enforced through a unique_together constraint. |
| Maintainability | **Containerization**: To ensure consistency across development and deployment environments, the application shall be runnable using Docker and Docker Compose. Backend and frontend services shall operate in separate containers. **Modularity**: The backend (Django REST Framework) and frontend (React) shall follow a loosely coupled architecture and communicate with each other via REST APIs.|
| Portability | The application shall run on Windows, Linux, and macOS. |
### 3.4 Database Requirements
The database must support fast indexing and querying by location, semantic tags and created time
Entities: 
* User, Profile, Post, Comments, Proposal, Job, Tag, Chat, Message, Transaction, ForumTopic, ForumComment, Review
* [Entity Relationships](https://github.com/rumeysaai/SWE573_term_project/wiki/Data-Entity-Relationship)
### 3.5 Design Constraints
* **Programming Language:** Backend language is Python (Django)
* **User Interface Framework:** React with TailwindCss or Material UI
* **Deployment:** The application must be containerized in Docker and run in deployed environment
* **Version Control:** Source code must be in git repository

## 4. Appendices
### 4.1 Glossary
* **Admin Panel:** Dashboard for moderators to oversee posts, users, and reports.
* **Community Guidelines:** Rules defining acceptable behavior.
* **Offer / Need:** User-created service posts displayed on the map.
* **Provider:** User who provides service to an Offer or provides service to a Need.
* **Receiver:** User who receives the service that provider gives.
* **Handshake/Negotiation:** A negotiation between provider and receiver.
* **Proposal:** A requested service that provider accepts or rejects. 
* **Job:** Tracks a proposal status for TimeBank transactions.
* **Semantic Tag:** Keyword describing the nature of a service.
* **TimeBank Hour:** Virtual currency equal to one hour of service.
* **Service Map:** Interactive visual interface showing posts by location.
* **Community Forum:** Online discussion space for community collaboration.
### 4.2 Supporting Information
 [Mockup Screens](https://github.com/rumeysaai/SWE573-Term-Project/wiki/Mockup-Screens)
