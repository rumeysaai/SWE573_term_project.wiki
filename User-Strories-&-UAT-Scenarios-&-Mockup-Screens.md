# **User Stories**

**Ozan** is a medical doctor I personally visit. On The Hive, however, he goes beyond his professional identity and offers holistic wellness experiences like "Singing Bowls Session" and "Vagus Nerve relaxation"

<img width="556" height="396" alt="Ekran Resmi 2025-12-18 23 42 19" src="https://github.com/user-attachments/assets/41880f1e-73e8-4f71-ac19-25c6e9d16ace" />


**Eda** is a psychologist who shares her passion for healthy living through "Homemade vinegar preparation" and "Homemade pickle workshop"

<img width="574" height="350" alt="Ekran Resmi 2025-12-18 23 43 30" src="https://github.com/user-attachments/assets/1a2b7c38-9530-41b0-afec-362da8c66cf9" />


**Erhan** offers "Homemade wine making workshop" at his vineyard in Tekirdağ. At the same time, as gardening becomes more physically challenging for him, he posts Needs to receive support from the community. 

<img width="577" height="329" alt="Ekran Resmi 2025-12-18 23 42 50" src="https://github.com/user-attachments/assets/1af3c0fc-fc5f-4905-8bfc-f6b5cf70e9c3" />

# UAT Scenarios

## **UAT Scenario 1: Non-Professional Service Offering and Appointment Scheduling (Ozan & Eda)**

This scenario tests Ozan, who is a doctor in his professional life, offering his hobby-based service “Singing Bowls” therapy on the platform, and Eda benefiting from this service.

**Preconditions:** Ozan is a registered user and states in his profile (Biography) that he is a doctor but is interested in holistic health. He has an available balance.
Eda is a registered user and is looking for activities to relieve stress.

**Steps:**
1. Ozan navigates to the “Create Post” page. He enters the title “Sound Therapy with Singing Bowls,” selects “Offer” as the type, writes “This is not a medical treatment; it is a relaxation session” in the description, and publishes the post.
2. Eda searches on the “Home” page using the “Relaxation” or “Wellness” tag and finds Ozan’s post.
3. Eda opens the post and clicks the “Make Proposal” button. In the note section, she writes “Are you available this weekend?”
4. Ozan receives a notification, reviews Eda’s profile (Psychologist, wellness enthusiast), and accepts the proposal with confidence.
5. The service takes place. Ozan marks the job as “Completed” in the system.

**Expected Results:**
* Ozan’s post details shall display the “Offer” tag.
* Upon completion, credits shall be deducted from Eda’s balance and added to Ozan’s balance (since Ozan is the service provider).
* The system shall allow Ozan to provide a service in a different category (Wellness) without issues, despite being a doctor by profession.

## **UAT Scenario 2: Support Request Due to Physical Limitation and Location-Based Posting (Erhan & Community)**

This scenario tests Erhan requesting help from the community for physical work in his vineyard and the fulfillment of this need. Location information (Tekirdağ) is critical.

**Preconditions:** Erhan is a registered user located in Tekirdağ.
The user has sufficient balance to receive services (e.g., at least 2 hours’ worth of credits).

**Steps:**
1. Erhan navigates to the “Create Post” page and selects “Need” as the post type.
2. He enters the following details:
Title: “Help with carrying crates during grape harvest”
Location: “Tekirdağ”
Description: “Due to a lower back condition, I cannot lift heavy items and need help for 2 hours.”
3. Another user (e.g., Ozan or any other volunteer) filters posts by the “Tekirdağ” location or the “Help” tag.
4. The user sends a proposal to Erhan’s post stating “I can help.”
5. Erhan accepts the proposal. After the work is completed, Erhan confirms completion.

**Expected Results:**
The post shall be listed as a “Need” and be visually distinguished using a different color or icon.
For this “Need” type transaction, the user who created the post (Erhan) shall pay the credits upon completion, and his balance shall decrease.
The description of Erhan’s physical limitation shall be clearly visible in the post details.

## **UAT Scenario 3: Skill-Sharing Workshop and Trust Building (Eda & Erhan)**

This scenario tests Eda’s participation in a workshop organized by Erhan and the post-experience “Review” system.

**Preconditions:** Erhan has created a post for a “Homemade Wine Workshop.”
Eda wants to learn fermentation processes due to her interest in making vinegar and pickles.

**Steps:**
1. Eda applies to and participates in Erhan’s workshop post.
2. After the job status is set to “Completed” in the system, Eda is presented with the “Review” screen.
3. Eda submits the following review for Erhan:
Friendliness: 5/5
Reliability: 5/5
Comment: “The vineyard house in Tekirdağ was wonderful, and his knowledge of fermentation will also be useful for my pickle-making.”
4. Erhan navigates to his profile page (“My Profile”).

**Expected Results:**
Eda’s review and ratings shall be visible on Erhan’s profile page.
Erhan’s “Work Quality” and “Friendliness” averages shall be recalculated to include the new rating.
References to “pickles” and “fermentation” in the comment shall demonstrate a meaningful and consistent interaction aligned with Eda’s personal interests.

# Mockup Scenarios

### Home Page & Map View

<img width="1445" height="824" alt="home" src="https://github.com/user-attachments/assets/e7c98bb2-43d1-4758-999e-ef344b98d7ba" />


### Offer / Need Preview & Detail

<img width="1231" height="743" alt="post-preview" src="https://github.com/user-attachments/assets/66f58a6a-5708-4f89-a7e4-3b4e3b3ea383" />
<img width="1455" height="835" alt="proposal-creating" src="https://github.com/user-attachments/assets/1426af37-b46f-4581-b3b7-2bc8323f9e10" />


### Create New Post

<img width="1230" height="746" alt="create-post" src="https://github.com/user-attachments/assets/f70b21eb-464d-4df2-8e85-acb0d1d2b92f" />

### Proposal Create & View & Accept Page

<img width="1455" height="835" alt="proposal-creating" src="https://github.com/user-attachments/assets/c51ec015-3eef-4681-9882-d1ef1c1649a2" />
<img width="1440" height="833" alt="proposal-review" src="https://github.com/user-attachments/assets/ca731354-6a98-4b92-bede-1d64e61cc182" />
<img width="1456" height="834" alt="proposal-review2" src="https://github.com/user-attachments/assets/e736fd7f-13ee-477b-a0ec-159555e08b6f" />
<img width="1448" height="834" alt="accepted-proposal" src="https://github.com/user-attachments/assets/9e22917f-a813-4be0-8ed2-e44e04065d1e" />

### Chat View

<img width="1455" height="828" alt="chat" src="https://github.com/user-attachments/assets/e7ee22d6-dc6e-44bf-9fca-de307e8762b1" />


### User Profile View

<img width="1451" height="826" alt="profile-review" src="https://github.com/user-attachments/assets/a92b2059-6e57-40c2-9325-486aa2cb0a5b" />
<img width="1450" height="830" alt="myprofile" src="https://github.com/user-attachments/assets/205a7f07-e60a-42bd-b700-ad95e51a267e" />

### Notification

<img width="366" height="277" alt="notification" src="https://github.com/user-attachments/assets/e08d34fb-cdf9-4d69-8c50-834682530492" />
<img width="1469" height="834" alt="proposal-notification" src="https://github.com/user-attachments/assets/91be65b1-e07e-4931-b21d-2aa5f5131afc" />

### Community Forums

<img width="1452" height="833" alt="forums" src="https://github.com/user-attachments/assets/cfaa863f-81cc-49f2-b1cd-11840f3a611d" />
<img width="1452" height="828" alt="forum-topic" src="https://github.com/user-attachments/assets/eadc234f-9a23-4ebc-84f5-60ed050f1600" />

### Approvals

<img width="1357" height="751" alt="approval" src="https://github.com/user-attachments/assets/b8331a40-e60f-473e-ba22-eefa83753435" />
<img width="1353" height="746" alt="approvals" src="https://github.com/user-attachments/assets/002f5c50-1bfb-4eb3-90f6-2c44e5a98c8a" />


### Admin Panel

<img width="1221" height="739" alt="adminpanel" src="https://github.com/user-attachments/assets/229e29fd-e650-4c6a-b2e4-29312c46f823" />


### Log in & Sign up Page

<img width="512" height="505" alt="Ekran Resmi 2025-10-21 19 31 03" src="https://github.com/user-attachments/assets/7ad6d1b7-6abe-4b9a-ad55-1486ffff587c" />
<img width="334" height="672" alt="Ekran Resmi 2025-10-21 19 31 39" src="https://github.com/user-attachments/assets/8bacf3f3-14f7-43b3-ac69-63bddea6bc25" />

### TimeBank Transaction History

<img width="1466" height="834" alt="timebank-history" src="https://github.com/user-attachments/assets/c1875ddb-1dc1-465b-87a9-f15d446bce5a" />




