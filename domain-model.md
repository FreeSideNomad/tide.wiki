# Tide Domain Model

## Overview

This document defines the core domain model for the Tide DBT AI Assistant using Domain-Driven Design (DDD) principles. It establishes the ubiquitous language and bounded contexts that form the foundation for all implementation work across epics, features, and user stories.

## Domain Narrative

Tide is a safety-first DBT (Dialectical Behavior Therapy) AI assistant that helps users develop emotional regulation skills through structured, evidence-based approaches. The domain model reflects this purpose through three primary bounded contexts:

**User Management** handles the identity and personalization aspects - who the user is, how they authenticate, and their preferences for interacting with the system. Each user has a single authentication provider (Google or Microsoft) and maintains notification preferences that control how Tide communicates with them.

**Questionnaire System** captures user preferences and DBT experience through a flexible question-and-response mechanism. Unlike traditional survey systems, Tide uses a single, evolving questionnaire where questions can be deprecated (hidden from new users) or added (automatically presented to existing users who haven't answered them). This approach ensures all users eventually provide responses to new questions without requiring complex versioning.

**Future Contexts** will include DBT Skills (decision trees and coaching) and Safety (crisis detection and response), but these are deferred to maintain focus on the core user onboarding experience.

## Bounded Contexts

### User Management Context
Manages user identity, authentication, and preferences. Users authenticate through external OAuth providers and maintain personalization settings that influence their Tide experience.

### Questionnaire Context
Handles the flexible questionnaire system that collects user preferences and DBT experience. Questions can be added or deprecated over time, with the system automatically tracking which questions each user has answered.

### DBT Skills Context (Future)
Will manage DBT skill delivery, decision trees, and personalized coaching.

### Safety Context (Future)
Will handle crisis detection, safety plans, and escalation protocols.

## User Management Context

### Aggregate Roots

#### User Aggregate
**Purpose**: Central identity and personalization hub for each Tide user
**Cardinality**:
- NotificationPreferences: One (required)
- UserResponse: Many (zero to many responses)

**Business Rules**:
- Each user must have exactly one unique email address
- Each user has exactly one authentication provider (Google or Microsoft)
- User profile must be created automatically in database upon successful OAuth authentication
- Users must complete pending questions before accessing main application features
- User deletion cascades to all owned entities (preferences, responses)

### Entities

| Entity | Purpose | Cardinality | Key Attributes |
|--------|---------|-------------|----------------|
| **User** (Root) | Core user identity | N/A | `UserId`, `EmailAddress`, `DisplayName`, `ProfileImageUrl`, `PreferredTimezone`, `RegistrationDate`, `LastActiveDate`, `IsActive`, `AuthenticationProvider` |
| **NotificationPreferences** | User communication settings | One per User | `UserId`, `EmailNotifications`, `PushNotifications`, `PreferredLanguage`, `QuietHoursStart`, `QuietHoursEnd` |
| **UserResponse** | Individual question answers | Many per User | `ResponseId`, `UserId`, `QuestionId`, `ResponseValue`, `SubmittedAt` |

### Value Objects

| Value Object | Purpose | Rules |
|--------------|---------|-------|
| **AuthenticationProvider** | OAuth provider identification | Provider name from enum (Google, Microsoft); External user ID immutable; Single provider per user |
| **EmailAddress** | Valid email with validation | Must follow RFC 5322; Case-insensitive; Immutable once created |
| **DisplayName** | User-friendly display name | 2-100 characters; Unicode allowed; User changeable |
| **Timezone** | User's preferred timezone | Valid IANA timezone identifier; Defaults to UTC |

### Domain Services

| Service | Purpose | Key Operations |
|---------|---------|----------------|
| **UserService** | Complete user lifecycle management | `RegisterUser()`, `CreateUserFromOAuth()`, `UpdateProfile()`, `GetPendingQuestions()`, `ValidateResponses()`, `SubmitResponses()` |
| **AuthenticationService** | OAuth flows and session management | `AuthenticateWithGoogle()`, `AuthenticateWithMicrosoft()`, `CreateSession()`, `ValidateSession()`, `CreateUserProfile()` |

### Repositories

| Repository | Purpose | Key Methods |
|------------|---------|-------------|
| **UserRepository** | User persistence and response management | `Save()`, `FindByEmail()`, `FindById()`, `FindByExternalUserId()`, `CreateFromOAuthProfile()`, `Delete()`, `RecordResponse()`, `FindUnansweredQuestions()`, `GetUserResponses()` |
| **SessionRepository** | Session state management (Redis) | `CreateSession()`, `GetSession()`, `UpdateLastAccessed()`, `ExpireSession()` |

### Domain Events

| Event | Trigger | Payload | Purpose |
|-------|---------|---------|----------|
| **UserRegistered** | New user completes registration | `UserId`, `EmailAddress`, `RegistrationDate`, `AuthProvider` | Welcome email, analytics |
| **UserCreatedFromOAuth** | User profile created from OAuth data | `UserId`, `EmailAddress`, `DisplayName`, `AuthProvider`, `ExternalUserId`, `CreatedAt` | First-time user onboarding |
| **UserLoggedIn** | Successful authentication | `UserId`, `SessionId`, `LoginTime`, `AuthProvider` | Security monitoring |
| **UserProfileUpdated** | Profile changes | `UserId`, `ChangedFields`, `UpdatedAt` | Audit trail |
| **QuestionResponseSubmitted** | User answers questions | `UserId`, `Responses: List<UserResponse>`, `SubmittedAt` | Progress tracking, batch submission support |

## Questionnaire Context

### Aggregate Roots

#### Question Aggregate
**Purpose**: Individual questions that can be asked to users for personalization
**Cardinality**:
- QuestionOption: Many (zero to many options for MCQ questions)

**Business Rules**:
- Questions can be deprecated (IsActive = false) to hide from new users
- New questions automatically appear for existing users who haven't answered them
- MCQ questions must have at least two options
- Question display order must be unique among active questions
- Deprecated questions preserve existing user responses

### Entities

| Entity | Purpose | Cardinality | Key Attributes |
|--------|---------|-------------|----------------|
| **Question** (Root) | Individual questionnaire item | N/A | `QuestionId`, `QuestionText`, `QuestionType`, `DisplayOrder`, `IsMandatory`, `IsActive`, `LocalizationKey`, `CreatedAt` |
| **QuestionOption** | MCQ answer choices | Many per Question | `OptionId`, `QuestionId`, `OptionText`, `DisplayOrder`, `LocalizationKey` |

### Value Objects

| Value Object | Purpose | Rules |
|--------------|---------|-------|
| **QuestionType** | Type of question (MCQ, Numeric, Text) | Enum with validation rules per type |
| **LocalizationKey** | Internationalization identifier | Unique key for translation lookup |

### Domain Services

| Service | Purpose | Key Operations |
|---------|---------|----------------|
| **QuestionnaireConfigurationService** | Question lifecycle management | `CreateQuestion()`, `AddOption()`, `UpdateDisplayOrder()`, `DeprecateQuestion()` |
| **LocalizationService** | Multi-language support | `GetLocalizedText()`, `GetSupportedLanguages()`, `FallbackToDefault()` |

### Repositories

| Repository | Purpose | Key Methods |
|------------|---------|-------------|
| **QuestionRepository** | Question persistence | `Save()`, `FindActiveQuestions()`, `FindById()`, `UpdateDisplayOrder()` |

### Domain Events

| Event | Trigger | Payload | Purpose |
|-------|---------|---------|----------|
| **QuestionCreated** | New question added | `QuestionId`, `QuestionText`, `CreatedAt` | Notify existing users |
| **QuestionDeprecated** | Question deactivated | `QuestionId`, `DeprecatedAt` | Analytics tracking |

## Cross-Context Integration

### User-Question Relationship
Users have many responses to questions, but questions exist independently of users. When new questions are created, the system identifies users who haven't answered them via the `GetPendingQuestions()` operation.

### Session Management
User sessions are managed separately from the core domain through Redis, containing authentication tokens and temporary state. Sessions reference users but don't affect the core domain model.

## Business Invariants

### Global Invariants
- Email addresses must be unique across all users
- Each user must have exactly one authentication provider
- Users cannot access main application until all mandatory pending questions are answered

### User Management Invariants
- User email address is immutable after creation
- User profile must be created in database immediately upon successful OAuth authentication
- Display name must be non-empty and within character limits
- Notification preferences must have valid quiet hours (start < end)
- Authentication provider must be from approved list (Google, Microsoft)
- OAuth authentication must create or retrieve existing user profile before session creation

### Questionnaire Invariants
- Active question display order must be unique
- MCQ questions must have at least two active options
- Question responses cannot be modified after submission
- Deprecated questions preserve all existing user responses
- New questions automatically become pending for all existing users

## Technology Mapping

### Persistence Strategy
- **PostgreSQL Tables**: User, NotificationPreferences, UserResponse, Question, QuestionOption
- **Redis Keys**: Session data with TTL, cached question data

### Session State (Redis)
- **UserSession**: `SessionId`, `UserId`, `CreatedAt`, `ExpiresAt`, `LastAccessedAt`
- **Authentication Tokens**: OAuth tokens with automatic expiration
- **Cached Data**: Frequently accessed questions and user preferences

### ORM Mapping (SQLAlchemy)
- Aggregate roots map to SQLAlchemy models with proper relationship definitions
- Repositories encapsulate all ORM operations
- Unit of Work pattern ensures transactional consistency
- Domain events published via SQLAlchemy event system

## Integration Points

### External Systems
- **Google OAuth API**: User authentication and basic profile data
- **Microsoft OAuth API**: Alternative authentication provider
- **Redis**: Session storage, caching, and temporary state
- **PostgreSQL**: All persistent domain data

### Future Integrations
- **Email Service**: Notification delivery based on user preferences
- **Analytics Platform**: User behavior and questionnaire completion tracking
- **Monitoring System**: Application health and domain event processing

## References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Patterns of Enterprise Application Architecture by Martin Fowler
- PostgreSQL Documentation
- Redis Documentation

---

This domain model serves as the authoritative source for ubiquitous language and serves as the foundation for all epics, features, user stories, and technical implementations. All team members should reference this document when discussing domain concepts or making implementation decisions.