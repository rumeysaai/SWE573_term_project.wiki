# 🐝 The Hive - User Manual
## 1. Introduction
The Hive is a TimeBank platform where community members accumulate "time" by providing services to one another and use this time to receive other services they need. The fundamental unit of exchange that replaces money is the "hour," and every type of service is considered of equal value.

## 2. Content
### 2.1 Sign Up & Login
* **Registration:** You can create an account by clicking the "Sign Up" button on the homepage and providing a valid email address and password.
* **Login:** You can access the system through the "Login" page using your existing account.
* **Initial Balance:** Every new user joining the system starts with an initial credit of 3 hours to begin contributing to the community.

## 3. Profile Management
Users can update their personal information via the "My Profile" page.

* **Profile Details:** You can edit your name, surname, biography, location, profile picture, and interests (semantic tags).
* **Balance Tracking:** You can view your current TimeBank credit and transaction history instantly on your profile.
* **Posts:** You can view your own offers and needs on your profile, as well as posts from other members. You can also track completed events and the TimeBank credit flow to get an impression of a person before sending them a proposal.

## 4. Posts & Discovery
**4.1 Post Types (Offer & Need)**
* **Offer**: Advertisements containing services you can provide to other users.
* **Need**: Requests for services you wish to receive from another user.

### 4.2 Post Details
When creating a post, you must provide the following information:

* **Title and Description:** Define the content of the service.
* **Post Type:** Select whether the created post is an Offer or a Need.
* **Location:** Select the post's region using geolocation-supported search.
* **Semantic Tags:** It is mandatory to select at least one verified tag from the Wikidata API.
* **Duration:** Specify the estimated number of hours the service will take.
* **Date and Time:** Specify when the service will take place.

### 4.3 Post View
Posts are displayed on the home page on a map and as a list. When the home page opens, the Offers tab is active, showing offers as blue dots on the map. Switching to the Needs tab reveals need posts, shown as orange dots on the map based on their location.

You can preview posts based on their added locations on the map or from the list below and view details by clicking the "View Post Details" button. You can leave comments on the post detail page and report any inappropriate comments.

## 5. Negotiation & Workflow
### 5.1 Proposals
You can send a proposal by clicking the "Send Proposal" button on a post of interest. Proposals follow these statuses: waiting, accepted, declined, completed, and cancelled.

The date selected for the offer or need must be at least 24 hours after the time of sending.

### 5.2 Proposal Status
If a proposal received or sent by the user is in the waiting status, a notification appears on the notification button.

Once a proposal is accepted, the provider or requester can change it to cancelled, and the balance deducted from the requester is refunded.

A proposal can be declined before acceptance. After service delivery and mutual confirmation, it moves to completed, finalizing the TimeBank transaction.

For cancelled proposals, transactions occur based on the reason for cancellation: if the expected person does not attend the meeting, the balance goes to the provider; if the provider cancels for other reasons, the credit is returned to the requester.

### 5.3 Chat System
You can use the messaging interface to discuss details with post owners. A private chat room is created for each post between the relevant users. A notification appears on the message box button when you receive a message related to an offer.

The "Send Message" button appears during the post preview. Messaging not related to the post is discouraged.

### 5.4 Confirmation & Credit Transfer
* **Acceptance**: When a proposal is accepted, the requester's balance is temporarily deducted.
* **Completion**: Once both parties approve the service (mutual confirmation), the credit is officially transferred to the service provider.
* **Cancellation**: If a cancellation occurs because a party failed to attend, the balance moves to the provider; otherwise, it is returned to the requester.

## 6. Reviews
After confirming the service, users can rate each other and leave comments.

* **Criteria:** Evaluations are based on criteria such as friendly, reliability, time management, and work quality.
* **Reputation:** The average rating is displayed on the user's profile, increasing their trustworthiness within the community.

## 7. Community Forum
You can join general community discussions via the "Forums" tab. The purpose of the forum is to strengthen community bonds, share ideas, and make announcements.

* **Topic Creation:** You can create new discussion topics and add images.
* **Interaction:** You can comment on existing topics and like forum messages.
* **Inappropriate Behavior:** If you see an inappropriate message in the forum, you can report it for admin review. Forum content must comply with community guidelines and contain respectful messages.

## 8. Admin Panel
The Admin monitors community activities on this page and can hide comments or posts related to inappropriate behavior. If you see any reported comments or posts, you are able to hide them to other users not to see.

Admins can view the most used tags in posts and forums, reported comments, and completed TimeBank transactions.