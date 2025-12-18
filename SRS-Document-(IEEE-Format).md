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
To provide an interactive Service Map for posting and discovering service "Offers" and "Needs."
To implement a TimeBank system for fair, hour-based reciprocity.
To host Community Forums for discussion and collective activity.
To provide an Admin Panel for community oversight and safety.
To create a user reputation score system with ratings.
The system will NOT include:
Any direct or indirect monetary transactions.
External payment gateway integration.
### 1.3 Definitions, Acronyms, and Abbreviations
Offer: A service a user is willing to provide.
Need: A service request posted by a user.
TimeBank Hour: The unit of value in the platform; one hour of service exchange.
Tag: A keyword describing the category of a post (e.g., tutoring, cooking).
Admin: A user with administrative privileges for community oversight.
User: Any registered community member participating in offers, needs or forums.
Service Map: Interactive map displaying user offers and needs.
Community Guidelines: Rules that define acceptable behavior within the platform.
### 1.4 References
IEEE Std 830-1998 – IEEE Recommended Practice for Software Requirements Specifications
[List all documents, links, or standards referenced (e.g., IEEE 830, project proposal, APIs, research papers).]
### 1.5 Overview
The remainder of this document is organized into two main sections: Overall Description (Section 2), which provides a high-level view of the product, its context, and its users, Specific Requirements (Section 3), which details the functional, external interface, and non-functional requirements necessary for system development and last section (Section 4) provides appendices, including a glossary and supporting visuals. 
## 2. Overall Description
### 2.1 Product Perspective
The Hive is a standalone web application accessible via standard web browsers. It will operate as an independent platform with a focus on a responsive front-end design. It relies on third-party map services (e.g., OpenStreetMap) for the geographic representation of services.
The system integrates:
A React-based front-end for dynamic rendering and responsiveness
A RESTful back-end API for managing users, posts, and TimeBank transactions
A database indexed by tags and location for fast querying
Integration with map services such as OpenStreetMap or Google Maps
### 2.2 Product Functions
* **Service Mapping & Exchange:** Managing offers and needs on the interactive map and allowing users to create posts, search by tags and filter the offers/needs. 
* **Timebank Exchange Management:** Implementing the Timebank system to track and manage hour-based value exchange, balance and transactions
* **Community/User Interaction:** Providing chat for one-to-one negotiation between users and community forums for collaboration and discussion.
* **Oversight:** Monitoring community health from an admin panel.
* **Authentication & Authorization:** Managing user sign-up, verification, login and access controls.
### 2.3 User Characteristics
* **Guest**: Unregistered user who can not browse posts.
* **User**: Registered user who offers and requests services. Users can create/edit posts, search/filter offers and needs, Chat with other users to negotiate, exchange TimeBank, create forum posts. 
* **Admin**: Moderator who monitors the platform for safety and system health. Admins can view posts, transactions, and access admin panel
* **Super Admin:** Higher level moderator with elevated privileges for managing system level issues (database, major technical support). Super admin can manage system issues.
### 2.4 Constraints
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
### 2.5 Assumptions and Dependencies
* **Assumption** Users voluntarily share approximate location.
* **Assumption** Users are expected to behave appropriately up to Community Rules.
* **Assumption** Admins will be active to observe safety of the platform.
* **Dependency** The system depends on a third party APIs for the Service Map.
* **Dependency** The system depends on the WikiData API for solution capable of searching by semantic tags.

## 3. Specific Requirements
### 3.1 Functional Requirements

User Management
* UM-1. The system shall allow account creation and register using valid email address.
* UM-2. The system shall allow registered users to view and edit their personal information on their profile pages such as name, email, location, biography, interested tags.
* UM-3. The system shall give 3 hours TimeBank credit for every new registered user.
* UM-4. The system shall allow users to view their TimeBank transactions.

Service Map
* SM-1. The system shall display an interactive Service Map showing all active Offers and Needs to all registered users.
* SM-2. The system shall allow filtering posts by given location, tag, service name or post owners username
* SM-3. The system shall display new created Offers or Needs on Service Map.

Offers and Needs
* ON-1. A User shall be able to create a new post (Offer/Need) that includes a title, description, at least one tag, estimated duration (in hours), and a user-defined location/region.
A User shall be able to edit, update, and delete only their own posts.
* ON-4. A User shall be able to use a private, one-to-one chat interface to view message/negotiation history with another user.
* ON-5. A User shall be able to utilize a negotiation mechanism (e.g., a time-boxed deal proposal) to formalize an exchange agreement with another user.

* 3.1.2. Semantic Tags
* ST-7. The System shall require a User to include at least one semantic tag (e.g., tutoring, cooking) when creating a post.
* ST-8.A User shall be able to view semantic tags displayed as filterable elements in the search interface and on the Service Map.

* 3.1.3. TimeBank System
* TS-9. Both the Provider and the Receiver shall be able to approve a service as completed via a confirmation system to trigger the TimeBank transaction.
* TS-10. The System shall automatically assign and track each User's TimeBank balance, measured in hours.
* TS-11. The System shall automatically credit each new User with an initial TimeBank balance of 3 hours upon successful sign-up.
* TS-12. The System shall automatically update the TimeBank balance by subtracting hours from the Receiver and adding the same hours to the Provider upon mutual confirmation of service completion (FR-9).
* TS-13. A User shall be able to view their complete transaction history, showing all earned and spent TimeBank hours.
* 3.1.4. Community Forums & User Profiles
* TS-14. A User shall be able to access general discussion forums- to share ideas, stories, and organize collective activities.
* TS-15. A User shall be able to post new topics, comment on posts, reply to comments, and "like" forum messages within forums.
* TS-16. A User shall be able to create and access online-based services/events (e.g., a virtual cooking class) organized within the community forums.
* TS-17. The System shall automatically send notifications to a User when someone interacts with their post or messages them.
* TS-18. A User shall be able to "favorite" Offers or Needs they are interested in for easy retrieval.
* TS-19. The System shall require a User to verify their identity via email or phone during the sign-up process.
* TS-20. The Receiver shall be required to rate the Provider based on service-type-specific categories after mutual confirmation of completion.
* TS-21. A User shall be able to view their own (and other users') TimeBank balance, contributions, and tags used on the User Profile, with the restriction that no reputation score or overall rating is displayed.
* 3.1.5. Admin Panel & Community Oversight
* FR-22. A User shall be able to post warnings against other users for inappropriate behavior, which will be visible to Admins, but shall not be able to directly block or report them.
* FR-23. A User shall be required to digitally acknowledge and sign on to system warnings detailing the community guidelines for behavior.
* FR-24. An Admin shall be able to view all active and completed posts (Offers/Needs) via the Admin Panel to track the overall state of exchanges and activity.
* FR-25. An Admin shall be able to access and view reports via the Admin Panel on key community metrics, including total exchanges, active users, and most-used tags.
* FR-26. An Admin shall be able to view the global TimeBank transaction history across the entire system.
* FR-27. An Admin shall be able to view the global TimeBank transaction history across the entire system.
* FR-28. An Admin shall be able to remove or hide posts that violate the stated community guidelines.
* FR-29. A rating system shall exist for both general and category-specific topics.
* FR-30. The system may include a super admin for escalated issues.
### 3.3 Nonfunctional Requirements
### 3.3 External Interface Requirements
#### 3.2.1 User Interfaces
Main Screens:
Home / Map View (shows offers & needs)
Create/Edit Post Form
Chat/Negotiation Interface
User Profile
Forum Page
Admin Panel Dashboard

#### 3.2.2 Hardware Interfaces
[Describe any hardware components and interfaces.]
#### 3.2.3 Software Interfaces
React.js front-end
Python-based RESTful API
OpenStreetMap or Google Maps API for geolocation
PostgreSQL for data storage
#### 3.2.4 Communication Interfaces
[Protocols, ports, data formats, or network requirements.]
### 3.3 Non-Functional Requirements
| Category | Requirement |
|-----------|--------------|
| Performance | [Example: System should handle 100 concurrent users.] |
| Security | [Example: All communication must use HTTPS.] |
| Usability | [Example: Interface must be accessible (WCAG 2.1 AA).] |
| Reliability | [Example: System uptime ≥ 99 %.] |
| Maintainability | [Example: Code shall be modular and documented.] |
| Portability | [Example: Should run on Windows, Linux, and macOS.] |
### 3.4 Database Requirements
The database must support fast indexing and querying by location, semantic tags and created time
Entities: User, Post, Tag, Message, Transaction, ForumPost, ForumComment, Rating
Relationships: 
User <-> Post (one-to-many)
User <-> Transaction (one-to-many)
Post <-> Tag (many-to-many)
### 3.5 Design Constraints
Programming Language: Backend language is Python (Django)
User Interface Framework: React with TailwindCss or Material UI

## 4. Appendices
### 4.1 Glossary
Admin Panel: Dashboard for moderators to oversee posts, users, and reports.
Community Guidelines: Rules defining acceptable behavior.
Offer / Need: User-created service posts displayed on the map.
Semantic Tag: Keyword describing the nature of a service.
TimeBank Hour: Virtual currency equal to one hour of service.
Service Map: Interactive visual interface showing posts by location.
Community Forum: Online discussion space for community collaboration.
### 4.2 Supporting Information
 [Mockup Screens](https://github.com/rumeysaai/SWE573-Term-Project/wiki/Mockup-Screens)

