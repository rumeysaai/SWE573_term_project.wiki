# Test Plan

**Project:** The Hive - Time Bank Application  
**Version:** 0.9  
**Date:** December 19, 2025

---

## 1. Introduction

### 1.1 Purpose
This test plan document describes the testing approach, scope, and strategy for The Hive Time Bank Application. It provides a comprehensive guide for testing activities to ensure the application meets quality standards and functional requirements.

### 1.2 Scope
This test plan covers:
- Backend API testing (Django REST Framework)
- Frontend unit testing (React)
- Frontend E2E testing (Playwright)
- Integration testing
- User acceptance testing

### 1.3 Objectives
- Verify all functional requirements are met
- Ensure application stability and reliability
- Validate user experience and interface usability
- Confirm data integrity and security
- Verify performance under normal conditions

---

## 2. Test Scope

### 2.1 In-Scope
- **Authentication & Authorization**
  - User registration
  - User login/logout
  - Session management
  - Password validation

- **Post Management**
  - Creating posts (Offer/Need)
  - Viewing posts
  - Filtering and searching posts
  - Post details
  - Post updates

- **Proposal System**
  - Creating proposals
  - Accepting/rejecting proposals
  - Proposal status management
  - Time balance transactions

- **Chat & Messaging**
  - Chat creation
  - Message sending/receiving
  - Message read status
  - Chat list management

- **Forum**
  - Forum topic creation
  - Forum comments
  - Topic viewing
  - Comment management

- **Profile Management**
  - User profile creation
  - Profile updates
  - Profile viewing
  - Time balance management

- **Review System**
  - Review creation
  - Review validation
  - Review averages calculation

### 2.2 Out-of-Scope
- Performance testing (load/stress)
- Security penetration testing
- Browser compatibility testing (limited to Chromium)
- Mobile app testing
- Third-party integration testing (Wikidata)

---

## 3. Test Strategy

### 3.1 Testing Levels
1. **Unit Testing**
   - Backend: Django test framework
   - Frontend: Jest + React Testing Library

2. **Integration Testing**
   - API endpoint testing
   - Database integration
   - Frontend-backend integration

3. **E2E Testing**
   - Playwright for user flow testing
   - Critical user journeys

4. **Regression Testing**
   - Automated test suite execution
   - Smoke testing after deployments

### 3.2 Testing Types
- **Functional Testing**: Verify features work as specified
- **UI Testing**: Verify user interface elements
- **API Testing**: Verify backend endpoints
- **Data Validation**: Verify data integrity
- **Error Handling**: Verify error scenarios

---

## 4. Test Environment

### 4.1 Test Environment Setup
- **Backend**: Django 4.x, PostgreSQL
- **Frontend**: React 18.x, Node.js 18.x
- **Testing Tools**:
  - Django Test Framework
  - Jest + React Testing Library
  - Playwright
- **Database**: PostgreSQL (test database)
- **Containerization**: Docker Compose

### 4.2 Test Data
- Test users (rumeysa/123456)
- Sample posts (Offer/Need)
- Test proposals
- Test chat conversations
- Forum topics and comments

---

## 5. Test Schedule

### 5.1 Test Phases
1. **Phase 1: Unit Testing** (Week 1-2)
   - Backend model tests
   - Backend view tests
   - Frontend component tests

2. **Phase 2: Integration Testing** (Week 3)
   - API integration tests
   - Database integration tests

3. **Phase 3: E2E Testing** (Week 4)
   - Critical user flows
   - Cross-feature testing

4. **Phase 4: Regression Testing** (Ongoing)
   - Automated test execution
   - Bug fix verification

### 5.2 Milestones
- **M1**: Unit tests complete (60 backend, 33 frontend)
- **M2**: E2E tests complete (29 tests)
- **M3**: All critical bugs fixed
- **M4**: Test documentation complete

---

## 6. Test Deliverables

1. Test Plan (this document)
2. Test Cases
3. Test Scripts
4. Test Results
5. Test Summary Report
6. Defect Reports
7. Test Traceability Matrix

---

## 7. Risk Assessment

### 7.1 High Risk Areas
- Authentication flow (login/logout)
- Time balance transactions
- Proposal acceptance workflow
- Real-time chat functionality

### 7.2 Mitigation Strategies
- Comprehensive unit test coverage
- E2E tests for critical flows
- Regular regression testing
- Code reviews and pair testing

---

## 8. Entry and Exit Criteria

### 8.1 Entry Criteria
- Development code complete
- Test environment ready
- Test data prepared
- Test cases reviewed and approved

### 8.2 Exit Criteria
- All critical test cases executed
- All high-priority bugs fixed
- Test coverage ≥ 60% (backend), ≥ 20% (frontend)
- Test summary report approved
- No critical bugs remaining

---

## 9. Roles and Responsibilities

- **Test Lead**: Test planning and coordination
- **Backend Testers**: API and backend testing
- **Frontend Testers**: UI and frontend testing
- **Automation Engineers**: E2E test development
- **Developers**: Unit test development

---

## 10. Tools and Technologies

- **Backend Testing**: Django Test Framework, pytest
- **Frontend Unit Testing**: Jest, React Testing Library
- **E2E Testing**: Playwright
- **Test Reporting**: Jest coverage, Playwright HTML reports
- **CI/CD**: GitHub Actions (if applicable)

---
# Backend Tests (Unit Tests & API Tests)
## API Tests
* python manage.py test api.tests.test_views --verbosity=2
* Found 28 test(s).
* Creating test database for alias 'default' ('file:memorydb_default?mode=memory&cache=shared')...
* Operations to perform:
*   Synchronize unmigrated apps: corsheaders, django_filters, messages, rest_framework, staticfiles
*   Apply all migrations: admin, api, auth, contenttypes, sessions
* Synchronizing apps without migrations:
*   Creating tables...
*     Running deferred SQL...
* Running migrations:
*   Applying contenttypes.0001_initial... OK
*   Applying auth.0001_initial... OK
*   Applying admin.0001_initial... OK
*   Applying admin.0002_logentry_remove_auto_add... OK
*   Applying admin.0003_logentry_add_action_flag_choices... OK
*   Applying api.0001_initial... OK
*   Applying api.0002_post_profile_tag_delete_task_post_tags... OK
*   Applying api.0003_remove_profile_timebank_balance_profile_time_balance_and_more... OK
*   Applying api.0004_post_date_post_frequency_post_participant_count... OK
*   Applying api.0005_request_chat... OK
*   Applying api.0006_tag_description_tag_label_tag_tag_id... OK
*   Applying api.0007_alter_tag_tag_id... OK
*   Applying api.0008_alter_tag_tag_id... OK
*   Applying api.0009_profile_interested_tags... OK
*   Applying api.0010_post_latitude_post_longitude... OK
*   Applying api.0011_post_location_display_name... OK
*   Applying api.0012_alter_profile_avatar... OK
*   Applying api.0013_profile_bio... OK
*   Applying api.0014_alter_profile_time_balance... OK
*   Applying api.0015_profile_location_profile_phone_profile_skills... OK
*   Applying api.0016_remove_profile_skills_comment... OK
*   Applying api.0017_comment_like_count... OK
*   Applying api.0018_post_image... OK
*   Applying api.0019_proposal... OK
*   Applying api.0020_proposal_requester_provider... OK
*   Applying api.0021_job... OK
*   Applying api.0022_alter_proposal_status... OK
*   Applying api.0023_alter_proposal_status... OK
*   Applying api.0024_remove_proposal_date_proposal_proposed_date_and_more... OK
*   Applying api.0025_proposal_proposed_location... OK
*   Applying api.0026_remove_chat_request_delete_request... OK
*   Applying api.0027_proposal_provider_approved_and_more... OK
*   Applying api.0028_review... OK
*   Applying api.0029_review_communication_review_work_quality... OK
*   Applying api.0030_alter_review_communication_alter_review_work_quality... OK
*   Applying api.0031_job_cancelled_by... OK
*   Applying api.0032_job_cancellation_reason... OK
*   Applying api.0033_recreate_chat_and_add_message... OK
*   Applying api.0034_add_wikidata_fields_to_tag... OK
*   Applying api.0035_forumtopic_forumcomment... OK
*   Applying api.0036_remove_forumtopic_semantic_tag_and_more... OK
*   Applying api.0037_forumtopic_image... OK
*   Applying api.0038_post_is_hidden... OK
*   Applying api.0039_comment_is_hidden_comment_report_count_and_more... OK
*   Applying api.0040_review_comment... OK
*   Applying api.0041_alter_chat_unique_together_chat_post_and_more... OK
*   Applying api.0042_alter_proposal_status... OK
*   Applying api.0043_proposal_api_proposa_request_78f54e_idx_and_more... OK
*   Applying api.0044_post_time... OK
*   Applying api.0045_profile_birth_date... OK
*   Applying contenttypes.0002_remove_content_type_name... OK
*   Applying auth.0002_alter_permission_name_max_length... OK
*   Applying auth.0003_alter_user_email_max_length... OK
*   Applying auth.0004_alter_user_username_opts... OK
*   Applying auth.0005_alter_user_last_login_null... OK
*   Applying auth.0006_require_contenttypes_0002... OK
*   Applying auth.0007_alter_validators_add_error_messages... OK
*   Applying auth.0008_alter_user_username_max_length... OK
*   Applying auth.0009_alter_user_last_name_max_length... OK
*   Applying auth.0010_alter_group_name_max_length... OK
*   Applying auth.0011_update_proxy_permissions... OK
*   Applying auth.0012_alter_user_first_name_max_length... OK
*   Applying sessions.0001_initial... OK
* System check identified no issues (0 silenced).

## Unit Tests
* test_chat_creation (api.tests.test_models.ChatModelTest.test_chat_creation)
* Test chat creation ... ok
* test_chat_unique_constraint (api.tests.test_models.ChatModelTest.test_chat_unique_constraint)
* Test that one chat per pair of users per post ... ok
* test_message_creation (api.tests.test_models.ChatModelTest.test_message_creation)
* Test message creation ... ok
* test_message_read_status (api.tests.test_models.ChatModelTest.test_message_read_status)
* Test message read status ... ok
* test_forum_comment_creation (api.tests.test_models.ForumModelTest.test_forum_comment_creation)
* Test forum comment creation ... ok
* test_forum_topic_creation (api.tests.test_models.ForumModelTest.test_forum_topic_creation)
* Test forum topic creation ... ok
* test_post_creation_need (api.tests.test_models.PostModelTest.test_post_creation_need)
* Test creating a need post ... ok
* test_post_creation_offer (api.tests.test_models.PostModelTest.test_post_creation_offer)
* Test creating an offer post ... ok
* test_post_with_coordinates (api.tests.test_models.PostModelTest.test_post_with_coordinates)
* Test post with geographic coordinates ... ok
* test_post_with_tags (api.tests.test_models.PostModelTest.test_post_with_tags)
* Test post with tags ... ok
* test_get_review_averages_no_reviews (api.tests.test_models.ProfileModelTest.test_get_review_averages_no_reviews)
* Test get_review_averages when user has no reviews ... ok
* test_get_review_averages_with_reviews (api.tests.test_models.ProfileModelTest.test_get_review_averages_with_reviews)
* Test get_review_averages calculation ... ok
* test_profile_auto_creation (api.tests.test_models.ProfileModelTest.test_profile_auto_creation)
* Test that profile is automatically created when user is created ... ok
* test_profile_default_avatar (api.tests.test_models.ProfileModelTest.test_profile_default_avatar)
* Test default avatar is set ... ok
* test_time_balance_validation (api.tests.test_models.ProfileModelTest.test_time_balance_validation)
* Test time balance validators ... ok
* test_proposal_acceptance_insufficient_balance (api.tests.test_models.ProposalModelTest.test_proposal_acceptance_insufficient_balance)
* Test proposal acceptance fails with insufficient balance ... ok
* test_proposal_acceptance_need_balance_deduction (api.tests.test_models.ProposalModelTest.test_proposal_acceptance_need_balance_deduction)
* Test balance deduction when accepting need proposal ... ok
* test_proposal_acceptance_offer_balance_deduction (api.tests.test_models.ProposalModelTest.test_proposal_acceptance_offer_balance_deduction)
* Test balance deduction when accepting offer proposal ... ok
* test_proposal_cancellation_refund (api.tests.test_models.ProposalModelTest.test_proposal_cancellation_refund)
* Test balance refund when cancelling accepted proposal ... ok
* test_proposal_completion_balance_transfer (api.tests.test_models.ProposalModelTest.test_proposal_completion_balance_transfer)
* Test balance transfer when completing proposal ... ok
* test_proposal_creation (api.tests.test_models.ProposalModelTest.test_proposal_creation)
* Test proposal creation ... ok
* test_review_creation (api.tests.test_models.ReviewModelTest.test_review_creation)
* Test review creation ... ok
* test_review_rating_validation (api.tests.test_models.ReviewModelTest.test_review_rating_validation)
* Test review rating validators ... ok
* test_review_unique_constraint (api.tests.test_models.ReviewModelTest.test_review_unique_constraint)
* Test that one review per proposal per reviewer ... ok
* test_custom_tag (api.tests.test_models.TagModelTest.test_custom_tag)
* Test custom tag creation ... ok
* test_tag_creation (api.tests.test_models.TagModelTest.test_tag_creation)
* Test tag creation ... ok
* test_tag_id_auto_increment (api.tests.test_models.TagModelTest.test_tag_id_auto_increment)
* Test tag_id auto increment ... ok
* test_tag_unique_name (api.tests.test_models.TagModelTest.test_tag_unique_name)
* Test tag name uniqueness ... ok

* ----------------------------------------------------------------------
* Ran 28 tests in 7.294s

* OK
* Destroying test database for alias 'default' ('file:memorydb_default?mode=memory&cache=shared')...
* Found 32 test(s).
* Creating test database for alias 'default' ('file:memorydb_default?mode=memory&cache=shared')...
* Operations to perform:
*   Synchronize unmigrated apps: corsheaders, django_filters, messages, rest_framework, staticfiles
*   Apply all migrations: admin, api, auth, contenttypes, sessions
* Synchronizing apps without migrations:
*   Creating tables...
*     Running deferred SQL...
* Running migrations:
*   Applying contenttypes.0001_initial... OK
*   Applying auth.0001_initial... OK
*   Applying admin.0001_initial... OK
*   Applying admin.0002_logentry_remove_auto_add... OK
*   Applying admin.0003_logentry_add_action_flag_choices... OK
*   Applying api.0001_initial... OK
*   Applying api.0002_post_profile_tag_delete_task_post_tags... OK
*   Applying api.0003_remove_profile_timebank_balance_profile_time_balance_and_more... OK
*   Applying api.0004_post_date_post_frequency_post_participant_count... OK
*   Applying api.0005_request_chat... OK
*   Applying api.0006_tag_description_tag_label_tag_tag_id... OK
*   Applying api.0007_alter_tag_tag_id... OK
*   Applying api.0008_alter_tag_tag_id... OK
*   Applying api.0009_profile_interested_tags... OK
*   Applying api.0010_post_latitude_post_longitude... OK
*   Applying api.0011_post_location_display_name... OK
*   Applying api.0012_alter_profile_avatar... OK
*   Applying api.0013_profile_bio... OK
*   Applying api.0014_alter_profile_time_balance... OK
*   Applying api.0015_profile_location_profile_phone_profile_skills... OK
*   Applying api.0016_remove_profile_skills_comment... OK
*   Applying api.0017_comment_like_count... OK
*   Applying api.0018_post_image... OK
*   Applying api.0019_proposal... OK
*   Applying api.0020_proposal_requester_provider... OK
*   Applying api.0021_job... OK
*   Applying api.0022_alter_proposal_status... OK
*   Applying api.0023_alter_proposal_status... OK
*   Applying api.0024_remove_proposal_date_proposal_proposed_date_and_more... OK
*   Applying api.0025_proposal_proposed_location... OK
*   Applying api.0026_remove_chat_request_delete_request... OK
*   Applying api.0027_proposal_provider_approved_and_more... OK
*   Applying api.0028_review... OK
*   Applying api.0029_review_communication_review_work_quality... OK
*   Applying api.0030_alter_review_communication_alter_review_work_quality... OK
*   Applying api.0031_job_cancelled_by... OK
*   Applying api.0032_job_cancellation_reason... OK
*   Applying api.0033_recreate_chat_and_add_message... OK
*   Applying api.0034_add_wikidata_fields_to_tag... OK
*   Applying api.0035_forumtopic_forumcomment... OK
*   Applying api.0036_remove_forumtopic_semantic_tag_and_more... OK
*   Applying api.0037_forumtopic_image... OK
*   Applying api.0038_post_is_hidden... OK
*   Applying api.0039_comment_is_hidden_comment_report_count_and_more... OK
*   Applying api.0040_review_comment... OK
*   Applying api.0041_alter_chat_unique_together_chat_post_and_more... OK
*   Applying api.0042_alter_proposal_status... OK
*   Applying api.0043_proposal_api_proposa_request_78f54e_idx_and_more... OK
*   Applying api.0044_post_time... OK
*   Applying api.0045_profile_birth_date... OK
*   Applying contenttypes.0002_remove_content_type_name... OK
*   Applying auth.0002_alter_permission_name_max_length... OK
*   Applying auth.0003_alter_user_email_max_length... OK
*   Applying auth.0004_alter_user_username_opts... OK
*   Applying auth.0005_alter_user_last_login_null... OK
*   Applying auth.0006_require_contenttypes_0002... OK
*   Applying auth.0007_alter_validators_add_error_messages... OK
*   Applying auth.0008_alter_user_username_max_length... OK
*   Applying auth.0009_alter_user_last_name_max_length... OK
*   Applying auth.0010_alter_group_name_max_length... OK
*   Applying auth.0011_update_proxy_permissions... OK
*   Applying auth.0012_alter_user_first_name_max_length... OK
*   Applying sessions.0001_initial... OK
* System check identified no issues (0 silenced).
* test_login_invalid_credentials (api.tests.test_views.AuthenticationAPITest.test_login_invalid_credentials)
* Test login with invalid credentials ... ok
* test_login_success (api.tests.test_views.AuthenticationAPITest.test_login_success)
* Test successful login ... ok
* test_logout (api.tests.test_views.AuthenticationAPITest.test_logout)
* Test logout ... ok
* test_register_duplicate_username (api.tests.test_views.AuthenticationAPITest.test_register_duplicate_username)
* Test registration with duplicate username ... ok
* test_register_password_mismatch (api.tests.test_views.AuthenticationAPITest.test_register_password_mismatch)
* Test registration with password mismatch ... ok
* test_register_success (api.tests.test_views.AuthenticationAPITest.test_register_success)
* Test successful user registration ... ok
* test_session_authenticated (api.tests.test_views.AuthenticationAPITest.test_session_authenticated)
* Test session endpoint for authenticated user ... ok
* test_session_unauthenticated (api.tests.test_views.AuthenticationAPITest.test_session_unauthenticated)
* Test session endpoint for unauthenticated user ... ok
* test_create_chat (api.tests.test_views.ChatAPITest.test_create_chat)
* Test creating a chat ... ok
* test_get_existing_chat (api.tests.test_views.ChatAPITest.test_get_existing_chat)
* Test getting existing chat ... ok
* test_get_messages (api.tests.test_views.ChatAPITest.test_get_messages)
* Test getting messages ... ok
* test_send_message (api.tests.test_views.ChatAPITest.test_send_message)
* Test sending a message ... ok
* test_create_comment (api.tests.test_views.CommentAPITest.test_create_comment)
* Test creating a comment ... ok
* test_delete_own_comment (api.tests.test_views.CommentAPITest.test_delete_own_comment)
* Test deleting own comment ... ok
* test_list_comments_for_post (api.tests.test_views.CommentAPITest.test_list_comments_for_post)
* Test listing comments for a post ... ok
* test_create_forum_comment (api.tests.test_views.ForumAPITest.test_create_forum_comment)
* Test creating a forum comment ... ok
* test_create_forum_topic (api.tests.test_views.ForumAPITest.test_create_forum_topic)
* Test creating a forum topic ... [ForumTopicSerializer] Creating topic with tag_ids: [], wikidata_ids: []
* ok
* test_create_post (api.tests.test_views.PostAPITest.test_create_post)
* Test creating a post ... ok
* test_filter_posts_by_type (api.tests.test_views.PostAPITest.test_filter_posts_by_type)
* Test filtering posts by type ... ok
* test_get_post_detail (api.tests.test_views.PostAPITest.test_get_post_detail)
* Test getting post details ... ok
* test_list_posts (api.tests.test_views.PostAPITest.test_list_posts)
* Test listing posts ... ok
* test_search_posts (api.tests.test_views.PostAPITest.test_search_posts)
* Test searching posts ... ok
* test_update_post_owner (api.tests.test_views.PostAPITest.test_update_post_owner)
* Test updating own post ... ok
* test_get_own_profile (api.tests.test_views.ProfileAPITest.test_get_own_profile)
* Test getting own profile ... ok
* test_get_user_profile (api.tests.test_views.ProfileAPITest.test_get_user_profile)
* Test getting another user's profile ... ok
* test_update_own_profile (api.tests.test_views.ProfileAPITest.test_update_own_profile)
* Test updating own profile ... ok
* test_accept_proposal (api.tests.test_views.ProposalAPITest.test_accept_proposal)
* Test accepting a proposal ... ok
* test_create_proposal (api.tests.test_views.ProposalAPITest.test_create_proposal)
* Test creating a proposal ... ok
* test_list_received_proposals (api.tests.test_views.ProposalAPITest.test_list_received_proposals)
* Test listing received proposals ... ok
* test_list_sent_proposals (api.tests.test_views.ProposalAPITest.test_list_sent_proposals)
* Test listing sent proposals ... ok
* test_both_parties_can_review (api.tests.test_views.ReviewAPITest.test_both_parties_can_review)
* Test that both requester and provider can review each other ... ok
* test_create_review (api.tests.test_views.ReviewAPITest.test_create_review)
* Test creating a review ... ok

* ----------------------------------------------------------------------
* Ran 32 tests in 8.036s

# Frontend Tests (Unit Tests & E2E Tests)
## Unit Tests


 PASS  src/test/unit_test/App.test.jsx (9.499 s)
  App Component
    ✓ renders app without crashing (189 ms)
    ✓ fetches CSRF token on mount (379 ms)
    ✓ checks session on mount (176 ms)
    ✓ handles session check failure gracefully (129 ms)

  console.log
    TagSelector Multi Value: 0 tags []

      at TagSelector (src/components/TagSelector.jsx:260:13)

  console.log
    TagSelector Multi Value: 0 tags []

      at TagSelector (src/components/TagSelector.jsx:260:13)

  console.log
    MyProfile: Rendering tags display. aboutMeData.interested_tags: []

      at src/pages/MyProfile.jsx:1558:29

  console.log
    MyProfile: No tags to display

      at src/pages/MyProfile.jsx:1573:31

  console.log
    TagSelector Multi Value: 0 tags []

      at TagSelector (src/components/TagSelector.jsx:260:13)

 FAIL  src/test/unit_test/routing.test.jsx (10.147 s)
  Routing
    ✓ redirects unauthenticated user from protected route (169 ms)
    ✕ allows access to public routes without authentication (1247 ms)
    ✓ redirects authenticated user from welcome page (96 ms)

  ● Routing › allows access to public routes without authentication

    Unable to find role="heading" and name `/Sign In/i`

    Ignored nodes: comments, script, style
    <body>
      <div>
        <div
          data-testid="memory-router"
        >
          <div
            data-testid="toaster"
          >
            Toaster
          </div>
          <div
            data-testid="browser-router"
          >
            <div>
              <div
                data-testid="navigate"
              >
                /home
              </div>
              <div
                class="flex flex-col min-h-screen"
              >
                <div
                  class="sticky top-0 z-50 bg-white border-b border-primary/20 shadow-sm"
                >
                  <div
                    class="flex items-center justify-between py-5 px-6 md:px-8 lg:px-12 bg-gradient-to-r from-primary/5 to-orange-500/10"
                  >
                    <div
                      class="flex items-center gap-3 cursor-pointer hover:opacity-80 transition-opacity"
                    >
                      <div
                        class="w-12 h-12 bg-primary rounded-2xl flex items-center justify-center text-white shadow-md"
                      >
                        <svg
                          aria-hidden="true"
                          class="lucide lucide-leaf w-6 h-6"
                          fill="none"
                          height="24"
                          stroke="currentColor"
                          stroke-linecap="round"
                          stroke-linejoin="round"
                          stroke-width="2"
                          viewBox="0 0 24 24"
                          width="24"
                          xmlns="http://www.w3.org/2000/svg"
                        >
                          <path
                            d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"
                          />
                          <path
                            d="M2 21c0-3 1.85-5.36 5.08-6C9.5 14.52 12 13 13 12"
                          />
                        </svg>
                      </div>
                      <div>
                        <h3
                          class="text-primary font-normal text-lg"
                        >
                          The Hive
                        </h3>
                        <p
                          class="text-xs text-gray-500 hidden sm:block"
                        >
                          Community-Oriented Service Offering Platform
                        </p>
                      </div>
                    </div>
                    <div
                      class="hidden lg:flex items-center gap-6 flex-1 justify-center"
                    >
                      <button
                        class="text-sm font-medium transition-colors hover:text-primary text-gray-700"
                      >
                        Home
                      </button>
                      <button
                        class="text-sm font-medium transition-colors hover:text-primary text-gray-700"
                      >
                        Forum
                      </button>
                      <button
                        class="text-sm font-medium transition-colors hover:text-primary text-gray-700"
                      >
                        How To
                      </button>
                      <button
                        class="text-sm font-medium transition-colors hover:text-primary text-gray-700"
                      >
                        About
                      </button>
                    </div>
                    <div
                      class="flex items-center gap-2 md:gap-3"
                    >
                      <div
                        class="flex items-center gap-2 bg-white px-3 md:px-4 py-2 rounded-full shadow-sm border"
                      >
                        <svg
                          aria-hidden="true"
                          class="lucide lucide-clock w-4 h-4 text-primary"
                          fill="none"
                          height="24"
                          stroke="currentColor"
                          stroke-linecap="round"
                          stroke-linejoin="round"
                          stroke-width="2"
                          viewBox="0 0 24 24"
                          width="24"
                          xmlns="http://www.w3.org/2000/svg"
                        >
                          <path
                            d="M12 6v6l4 2"
                          />
                          <circle
                            cx="12"
                            cy="12"
                            r="10"
                          />
                        </svg>
                        <span
                          class="text-sm font-medium hidden sm:inline"
                        >
                          Balance: 
                          0
                           Hours
                        </span>
                      </div>
                      <div
                        class="relative"
                      >
                        <button
                          class="inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 [&_svg]:pointer-events-none [&_svg]:size-4 [&_svg]:shrink-0 hover:text-accent-foreground h-10 w-10 relative hover:bg-primary/10"
                        >
                          <svg
                            aria-hidden="true"
    ...

      92 |
      93 |    
    > 94 |     const heading = await screen.findByRole('heading', { name: /Sign In/i });
         |                                  ^
      95 |     expect(heading).toBeInTheDocument();
      96 |
      97 |  

      at waitForWrapper (node_modules/@testing-library/dom/dist/wait-for.js:163:27)
      at findByRole (node_modules/@testing-library/dom/dist/query-helpers.js:86:33)
      at Object.<anonymous> (src/test/unit_test/routing.test.jsx:94:34)

 FAIL  src/test/unit_test/Home.test.jsx (12.295 s)
  Home Page
    ✕ renders home page (68 ms)
    ✓ fetches posts on mount (42 ms)
    ✕ displays posts when loaded (5009 ms)
    ✓ handles filter changes (10 ms)
    ✕ handles search functionality (1046 ms)

  ● Home Page › renders home page

    TestingLibraryElementError: Unable to find an element by: [data-testid="toaster"]

    Ignored nodes: comments, script, style
    <body>
      <div>
        <div
          data-testid="browser-router"
        >
          <div
            class="flex items-center justify-center h-screen bg-gray-50"
          >
            <svg
              aria-hidden="true"
              class="lucide lucide-loader-circle w-12 h-12 text-primary animate-spin"
              fill="none"
              height="24"
              stroke="currentColor"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              viewBox="0 0 24 24"
              width="24"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                d="M21 12a9 9 0 1 1-6.219-8.56"
              />
            </svg>
            <p
              class="ml-4 text-lg text-gray-700"
            >
              Loading...
            </p>
          </div>
        </div>
      </div>
    </body>

      90 |     renderWithRouter(<Home />);
      91 |     
    > 92 |     expect(screen.getByTestId('toaster') || screen.getByText(/home/i)).toBeInTheDocument();
         |                   ^
      93 |   });
      94 |
      95 |   test('fetches posts on mount', async () => {

      at Object.getElementError (node_modules/@testing-library/dom/dist/config.js:37:19)
      at node_modules/@testing-library/dom/dist/query-helpers.js:76:38
      at node_modules/@testing-library/dom/dist/query-helpers.js:52:17
      at getByTestId (node_modules/@testing-library/dom/dist/query-helpers.js:95:19)
      at Object.<anonymous> (src/test/unit_test/Home.test.jsx:92:19)

  ● Home Page › displays posts when loaded

    thrown: "Exceeded timeout of 5000 ms for a test.
    Use jest.setTimeout(newTimeout) to increase the timeout value, if this is a long-running test."

      124 |   });
      125 |
    > 126 |   test('displays posts when loaded', async () => {
          |   ^
      127 |     
      128 |     const now = new Date();
      129 |     const mockPosts = {

      at src/test/unit_test/Home.test.jsx:126:3
      at Object.<anonymous> (src/test/unit_test/Home.test.jsx:66:1)

  ● Home Page › handles search functionality

    expect(jest.fn()).toHaveBeenCalledWith(...expected)

    Expected: "/posts/", ObjectContaining {"params": ObjectContaining {"search": "test query"}}
    Received
           1: "/posts/", {"params": {}}
           2: "/posts/", {"params": {}}

    Number of calls: 2

    Ignored nodes: comments, script, style
    <html>
      <head />
      <body>
        <div>
          <div
            data-testid="browser-router"
          >
            <div
              class="flex flex-col gap-6 bg-gray-50 pb-4"
            >
              <div
                class="space-y-4 mt-6"
              >
                <div
                  class="flex gap-3 items-center"
                >
                  <div
                    class="relative flex-1"
                  >
                    <svg
                      aria-hidden="true"
                      class="lucide lucide-search absolute left-3 top-1/2 transform -translate-y-1/2 w-4 h-4 text-gray-400"
                      fill="none"
                      height="24"
                      stroke="currentColor"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      viewBox="0 0 24 24"
                      width="24"
                      xmlns="http://www.w3.org/2000/svg"
                    >
                      <path
                        d="m21 21-4.34-4.34"
                      />
                      <circle
                        cx="11"
                        cy="11"
                        r="8"
                      />
                    </svg>
                    <input
                      class="flex h-10 w-full rounded-md border px-3 py-2 text-base ring-offset-background file:border-0 file:bg-transparent file:text-sm file:font-medium file:text-foreground placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 md:text-sm pl-10 bg-white border-primary/20 focus:border-primary"
                      placeholder="Search by title, description, tag, location, or username..."
                      value="t"
                    />
                  </div>
                  <a
                    href="/post/new"
                  >
                    <button
                      class="inline-flex items-center justify-center gap-2 text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 [&_svg]:pointer-events-none [&_svg]:size-4 [&_svg]:shrink-0 h-11 rounded-md px-8 shadow-md bg-primary hover:bg-primary/90 text-white whitespace-nowrap"
                    >
                      <svg
                        aria-hidden="true"
                        class="lucide lucide-leaf w-4 h-4 mr-2"
                        fill="none"
                        height="24"
                        stroke="currentColor"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                        viewBox="0 0 24 24"
                        width="24"
                        xmlns="http://www.w3.org/2000/svg"
                      >
                        <path
                          d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"
                        />
                        <path
                          d="M2 21c0-3 1.85-5.36 5.08-6C9.5 14.52 12 13 13 12"
                        />
                      </svg>
                      Publish an Offer
                    </button>
                  </a>
                </div>
              </div>
              <div>
                <div
                  class="rounded-lg border bg-card text-card-foreground overflow-hidden shadow-md border-primary/20"
                >
                  <div
                    class="p-0"
                  >
                    <div
                      class="h-[400px] w-full relative"
                    >
                      <div
                        class="bg-gradient-to-br from-orange-500/10 via-gray-50 to-primary/10 h-full flex items-center justify-center"
                      >
                        <div
                          class="text-gray-500 text-center z-10"
                        >
                          <svg
                            aria-hidden="true"
                            class="lucide lucide-map-pin w-8 h-8 mx-auto mb-2 text-primary"
                            fill="none"
                            height="24"
                            stroke="currentColor"
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            stroke-width="2"
                            viewBox="0 0 24 24"
                            width="24"
                            xmlns="http://www.w3.org/2000/svg"
                          >
                            <path
                              d="M20 10c0 4.993-5.539 10.193-7.399 11.799a1 1 0 0 1-1.202 0C9.539 20.193 4 14.993 4 10a8 8 0 0 1 16 0"
                            />
                            <circle
                              cx="12"
                              cy="10"
                              r="3"
                            />
                          </svg>
                          <p>
                            No posts with location data
                          </p>
                          <p
                            class="text-sm"
                          >
                            Posts with latitude and longitude will appear on the map
                          </p>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              <div>
                <div>
                  <div
                    class="w-full flex rounded-md bg-gray-200/50 border border-primary/20 p-1 "
                  >
                    <button
                      class="flex-1 inline-flex items-center justify-center whitespace-nowrap rounded-md px-3 py-1.5 text-sm font-medium ring-offset-background transition-all focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 bg-[#2A77EB] text-white "
                    >
                      <svg
                        aria-hidden="true"
                        class="lucide lucide-leaf w-4 h-4 mr-2"
                        fill="none"
                        height="24"
                        stroke="currentColor"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                        viewBox="0 0 24 24"
                        width="24"
                        xmlns="http://www.w3.org/2000/svg"
                      >
                        <path
                          d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"
                        />
                        <path
                          d="M2 21c0-3 1.85-5.36 5.08-6C9.5 14.52 12 13 13 12"
                        />
                      </svg>
                      Offers (
                      0
                      )
                    </button>
                    <button
                      class="flex-1 inline-flex items-center justify-center whitespace-nowrap rounded-md px-3 py-1.5 text-sm font-medium ring-offset-background transition-all focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 hover:bg-gray-100 "
                    >
                      <svg
                        aria-hidden="true"
                        class="lucide lucide-package w-4 h-4 mr-2"
                        fill="none"
                        height="24"
                        stroke="currentColor"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                        viewBox="0 0 24 24"
                        width="24"
                        xmlns="http://www.w3.org/2000/svg"
                      >
                        <path
                          d="M11 21.73a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73z"
                        />
                        <path
                          d="M12 22V12"
                        />
                        <polyline
                          points="3.29 7 12 12 20.71 7"
                        />
                        <path
                          d="m7.5 4.27 9 5.15"
                        />
                      </svg>
                      Needs (
                      0
                      )
                    </button>
                  </div>
                  <div
                    class="mt-4 mt-4"
                  >
                    <p
                      class="text-gray-500 text-center py-4"
                    >
                      No offers found matching the filter.
                    </p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </body>
    </html>

      207 |       
      208 |       await waitFor(() => {
    > 209 |         expect(mockApiGet).toHaveBeenCalledWith(
          |                            ^
      210 |           '/posts/',
      211 |           expect.objectContaining({
      212 |             params: expect.objectContaining({

      at src/test/unit_test/Home.test.jsx:209:28
      at runWithExpensiveErrorDiagnosticsDisabled (node_modules/@testing-library/dom/dist/config.js:47:12)
      at checkCallback (node_modules/@testing-library/dom/dist/wait-for.js:124:77)
      at checkRealTimersCallback (node_modules/@testing-library/dom/dist/wait-for.js:118:16)
      at Timeout.task [as _onTimeout] (node_modules/jsdom/lib/jsdom/browser/Window.js:516:19)

-------------------------|---------|----------|---------|---------|-------------------------------------------
File                     | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s                         
-------------------------|---------|----------|---------|---------|-------------------------------------------
All files                |   22.47 |    11.87 |    16.7 |   23.47 |                                           
 src                     |   56.25 |    55.26 |      60 |   56.98 |                                           
  App.jsx                |   81.81 |    95.45 |      80 |   82.81 | 75,153-162,167-172                        
  api.js                 |       0 |        0 |       0 |       0 | 4-46                                      
  index.js               |       0 |      100 |     100 |       0 | 6-7                                       
  reportWebVitals.js     |       0 |        0 |       0 |       0 | 1-8                                       
 src/components          |   41.03 |     19.2 |      24 |   42.43 |                                           
  Footer.jsx             |      25 |       75 |   11.11 |      25 | 12,60-144                                 
  Header.jsx             |   53.48 |    29.19 |    23.4 |   54.47 | ...28,137-139,152,169,174,178,199,208-651 
  TagSelector.jsx        |    28.3 |     9.31 |   31.57 |    30.3 | 16,44-92,97-173,185,197-245,274-286,298   
 src/components/ui       |   57.47 |    51.11 |   32.25 |   57.98 |                                           
  SimpleAvatar.jsx       |      75 |    33.33 |      50 |      75 | 12                                        
  SimpleDialog.jsx       |   46.15 |       50 |   14.28 |   41.66 | 5-16,27,31,35                             
  SimpleSelect.jsx       |      40 |        0 |       0 |      40 | 4-5,14                                    
  SimpleTabs.jsx         |   77.41 |    71.42 |      75 |   85.18 | 6-7,20,31                                 
  avatar.jsx             |   66.66 |      100 |       0 |   66.66 | 7,15,23                                   
  badge.jsx              |     100 |      100 |     100 |     100 |                                           
  button.jsx             |     100 |    66.66 |     100 |     100 | 37                                        
  card.jsx               |   88.88 |      100 |   66.66 |   88.88 | 31,44                                     
  checkbox.jsx           |     100 |      100 |     100 |     100 |                                           
  dialog.jsx             |   77.27 |      100 |   16.66 |   77.27 | 18,53,63,70,78                            
  input.jsx              |     100 |      100 |     100 |     100 |                                           
  label.jsx              |     100 |      100 |     100 |     100 |                                           
  progress.jsx           |   66.66 |        0 |       0 |   66.66 | 7                                         
  select.jsx             |       0 |        0 |       0 |       0 | 7-107                                     
  separator.jsx          |     100 |       75 |     100 |     100 | 18                                        
  switch.jsx             |       0 |      100 |       0 |       0 | 6-22                                      
  table.jsx              |       0 |      100 |       0 |       0 | 7-91                                      
  tabs.jsx               |       0 |      100 |       0 |       0 | 6-39                                      
  textarea.jsx           |     100 |       50 |     100 |     100 | 8                                         
 src/lib                 |     100 |      100 |     100 |     100 |                                           
  utils.js               |     100 |      100 |     100 |     100 |                                           
 src/pages               |   21.08 |    10.48 |   13.09 |   22.21 |                                           
  About.jsx              |     100 |      100 |     100 |     100 |                                           
  AdminDashboard.jsx     |       0 |        0 |       0 |       0 | 12-706                                    
  Approval.jsx           |   15.95 |     4.87 |      10 |   17.02 | ...7,321-361,366-414,421-496,504,522-1386 
  Chat.jsx               |   49.23 |       25 |   38.46 |   52.45 | 35-41,44-65,86-89,110,135-164             
  ChatBox.jsx            |       0 |        0 |       0 |       0 | 10-229                                    
  FAQ.jsx                |     100 |      100 |     100 |     100 |                                           
  Forum.jsx              |   13.41 |     4.34 |       5 |   14.66 | 28-67,73-112,120-142,146-147,177-286      
  ForumDetails.jsx       |       0 |        0 |       0 |       0 | 20-215                                    
  Forums.jsx             |   66.66 |    31.81 |   33.33 |   69.56 | 38-39,71-146                              
  Home.jsx               |    64.1 |    34.83 |   45.45 |   65.71 | ...94,201,208,221,268-305,364-393,453-743 
  HowTo.jsx              |   33.33 |      100 |      50 |   33.33 | 234-235                                   
  Login.jsx              |   88.88 |      100 |     100 |   88.23 | 39-40                                     
  MyProfile.jsx          |   21.18 |    15.55 |    8.19 |   23.26 | ...029-1540,1560-1562,1592-1664,1719-2111 
  Policy.jsx             |     100 |      100 |     100 |     100 |                                           
  Post.jsx               |   18.51 |    21.58 |    4.76 |    20.4 | ...78,182-202,206-207,211-284,289,326-671 
  PostDetails.jsx        |   15.96 |     1.86 |    8.33 |   16.66 | ...06-139,144-152,157-172,177-187,199-554 
  Profile.jsx            |   20.14 |     2.95 |    7.89 |   21.87 | 54-247,275-868                            
  Proposal.jsx           |   17.92 |     4.15 |    12.5 |   18.77 | ...8-316,321,325-396,401,405-565,585-1002 
  ProposalReview.jsx     |   15.74 |     2.88 |      12 |   16.34 | ...22-224,228,232-283,288,292-308,328-759 
  Review.jsx             |      18 |     3.03 |   13.63 |   17.34 | 47-120,129-141,150-190,205-480            
  Signup.jsx             |   17.71 |     11.2 |   10.81 |   19.37 | ...93,198-283,458-480,542,546-562,618-797 
  TimeBank.jsx           |     100 |      100 |     100 |     100 |                                           
  ToS.jsx                |     100 |      100 |     100 |     100 |                                           
  TopicDetail.jsx        |   32.05 |    36.36 |      20 |   32.89 | 45-47,54-86,91-103,108-127,144,163-356    
  Welcome.jsx            |   15.38 |       25 |    5.55 |   15.38 | 10-19,54-227                              
 src/services            |   31.16 |      3.8 |   57.14 |    31.2 |                                           
  notificationService.js |   31.16 |      3.8 |   57.14 |    31.2 | ...85,300-303,309-310,315-316,321-322,343 
 src/test/e2e            |       0 |        0 |       0 |       0 |                                           
  about-howto.spec.js    |       0 |        0 |       0 |       0 | 1-119                                     
  auth.spec.js           |       0 |        0 |       0 |       0 | 1-204                                     
  chat.spec.js           |       0 |        0 |       0 |       0 | 1-77                                      
  forum.spec.js          |       0 |        0 |       0 |       0 | 1-142                                     
  helpers.js             |       0 |        0 |       0 |       0 | 4-111                                     
  navigation.spec.js     |       0 |        0 |       0 |       0 | 1-77                                      
  posts.spec.js          |       0 |        0 |       0 |       0 | 1-111                                     
  profile.spec.js        |       0 |        0 |       0 |       0 | 1-92                                      
-------------------------|---------|----------|---------|---------|-------------------------------------------
Test Suites: 6 failed, 2 passed, 8 total
Tests:       12 failed, 21 passed, 33 total
Snapshots:   0 total
Time:        13.984 s
Ran all test suites matching /test\/unit_test/i.

## E2E Tests

* [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@40',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@40',
*       _title: 'Wait for navigation',
*       _parentStep: undefined,
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224800913,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/auth.spec.js:110:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/chat.spec.js:22:3 › Chat › should navigate to chat page when authenticated
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/chat.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224807800,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/chat.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/chat.spec.js:34:3 › Chat › should display chat list when authenticated
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/chat.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@50',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@50',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224812075,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/chat.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/chat.spec.js:48:3 › Chat › should send a message in chat
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/chat.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224812295,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/chat.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/forum.spec.js:22:3 › Forum › should navigate to forum page when authenticated
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/forum.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224814313,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/forum.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/forum.spec.js:34:3 › Forum › should display forum topics list
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/forum.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224821185,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/forum.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/forum.spec.js:48:3 › Forum › should create a new forum topic
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/forum.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224825413,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/forum.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/forum.spec.js:82:3 › Forum › should view forum topic details
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/forum.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224825668,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/forum.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/forum.spec.js:105:3 › Forum › should add comment to forum topic
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/forum.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224827628,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/forum.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* …src/test/e2e/navigation.spec.js:30:3 › Navigation › should show navigation links in header when authenticated
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/navigation.spec.js:32:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@40',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@40',
*       _title: 'Wait for navigation',
*       _parentStep: undefined,
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224838784,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/navigation.spec.js:32:26',
*       cause: undefined
*     }
*   }
* }
* … src/test/e2e/navigation.spec.js:51:3 › Navigation › should navigate to post creation page when authenticated
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/navigation.spec.js:53:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@40',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@40',
*       _title: 'Wait for navigation',
*       _parentStep: undefined,
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224839044,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/navigation.spec.js:53:26',
*       cause: undefined
*     }
*   }
* }
* …romium] › src/test/e2e/posts.spec.js:22:3 › Posts › should display posts list on home page when authenticated
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/posts.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224841031,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/posts.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/posts.spec.js:35:3 › Posts › should filter posts by type
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/posts.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224848901,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/posts.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/posts.spec.js:49:3 › Posts › should search posts
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/posts.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224852197,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/posts.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/posts.spec.js:67:3 › Posts › should create a new post when authenticated
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/posts.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224852276,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/posts.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/posts.spec.js:97:3 › Posts › should view post details
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/posts.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224854346,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/posts.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/profile.spec.js:22:3 › Profile › should navigate to profile page when authenticated
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/profile.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224862279,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/profile.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/profile.spec.js:34:3 › Profile › should view own profile
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/profile.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224865498,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/profile.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/profile.spec.js:48:3 › Profile › should edit profile
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/profile.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224865544,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/profile.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
* [chromium] › src/test/e2e/profile.spec.js:79:3 › Profile › should view other user profile
* Login error: page.waitForURL: Timeout 10000ms exceeded.
* =========================== logs ===========================
* waiting for navigation to "**/home" until "load"
* ============================================================
*     at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)
*     at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/profile.spec.js:8:26 {
*   name: 'TimeoutError',
*   [Symbol(step)]: {
*     location: {
*       file: '/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js',
*       line: 42,
*       column: 16,
*       function: 'loginTestUser'
*     },
*     category: 'pw:api',
*     title: 'Wait for navigation',
*     apiName: 'page.waitForURL',
*     params: { info: [Object] },
*     group: undefined,
*     stepId: 'pw:api@41',
*     boxedStack: undefined,
*     steps: [],
*     attachmentIndices: [],
*     info: TestStepInfoImpl {
*       annotations: [],
*       _testInfo: [TestInfoImpl],
*       _stepId: 'pw:api@41',
*       _title: 'Wait for navigation',
*       _parentStep: [TestStepInfoImpl],
*       skip: [Function (anonymous)]
*     },
*     complete: [Function: complete],
*     endWallTime: 1766224867647,
*     error: {
*       message: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================',
*       stack: 'TimeoutError: page.waitForURL: Timeout 10000ms exceeded.\n' +
*         '=========================== logs ===========================\n' +
*         'waiting for navigation to "**/home" until "load"\n' +
*         '============================================================\n' +
*         '    at loginTestUser (/Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/helpers.js:42:16)\n' +
*         '    at /Users/rumeysaakgunileri/Documents/repos/SWE573_term_project/frontend/src/test/e2e/profile.spec.js:8:26',
*       cause: undefined
*     }
*   }
* }
*   1 failed
*     [chromium] › src/test/e2e/auth.spec.js:132:3 › Authentication Flow › should register new user ──
*   27 skipped
*   6 passed (1.8m)
<img width="1312" height="661" alt="Ekran Resmi 2025-12-20 13 04 02" src="https://github.com/user-attachments/assets/863ab927-feb9-4f15-8bb6-98e1ba890dd6" />
