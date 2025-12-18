# Functional Requirements
## Service Map & Offers

1. System should include an interactive service map
2. Each post should contain title, description, tags, duration, location
3. Users should be able to create, edit, update, and delete their own posts
4. The service map should provide searching and filtering by tag, location or type
5. There should be a chat interface showing message history between two users ( direct messages may be)

**Elicitation Questions**
* Should the Service Map allow users to filter posts by tag, location, or type (Offer / Need)? (Yes)
* Should there be a notification system that alerts users when someone interacts with their post?
* Should users be able to favorite offers or needs they are interested in?
* Should each user see their own neighborhood and there be any limit on locations to interact with posts?
* Should the platform allow blocking or reporting of other users for inappropriate behavior?

## Semantic Tags
1. All posts must include at least one semantic tag describing the service (tutoring, cooking, companionship)
2. Tags should be searchable and filterable for users

**Elicitation Questions**
* Should tags be displayed as filters in the search bar and on the Service Map?

## Admin Panel & Community Oversight
1. Admins be able to access the posts to track state of offers and services, reports like total exchanges, active users, or top tags

**Elicitation Questions**
* Should admins be able to remove or hide posts that violate community guidelines?

## Time Bank System

1. The system should assign each user a TimeBank balance measured in hours and also each user should start with some credit for ex. 3 hours.

**Elicitation Questions**
* Should there be a transaction history showing all TimeBank activities (earned/spent hours)?
* Should users be able to donate or transfer TimeBank hours to others?
* Should each service exchange automatically add hours to one user’s account and subtract the same number of hours from the other’s or there should be a confirmation/approval mechanism?

## Community Forums
1. There should be discussion forums for users to share content
2. Users should verify their identity via email or phone while they are signing up

**Elicitation Questions**
* Should users be able to post, comment, reply, and like forum messages?
* Should users have profiles showing their contributions, tags used, and TimeBank balance (without reputation scores)?
* Should there be community events (like group projects or workshops) that members can join to get extra credit or just join with a credit?
* Should the system send email/notification to suggest nearby offers through past activities of users?

#  Non-Functional Requirements

* Should the platform have a responsive front-end design?
* Should the user interface be built with React for dynamic rendering?
* How should be the interface (minimalist, user friendly) ?
* How many concurrent users should platform be able to handle?
* Should the database be indexed by tags and location to support fast queries?
* Should all communication be secured via HTTPS?
* Should user passwords be hashed before storage?
* Should map services integrate with OpenStreetMap or Google Maps API?