# Feature 1: Google OAuth Authentication

## Feature Overview

Implement Google OAuth 2.0 authentication flow to enable secure user authentication and capture basic profile information for the Tide DBT application. This feature uses standard FastAPI session management with Redis backend for scalable, stateless session handling and middleware-based authentication protection.

## Business Context

This feature provides the primary authentication method for users to securely access the Tide application. Google OAuth is chosen as the first implementation due to its widespread adoption and reliability. The authentication system uses FastAPI's standard session management with Redis storage and middleware for automatic route protection, enabling horizontal scaling without sticky sessions.

## Domain Model Integration

This feature implements the **User Management Context** from the domain model:

### Domain Objects Used
- **User Aggregate Root**: Created/updated during authentication
- **AuthenticationProvider Value Object**: Google provider with external user ID
- **NotificationPreferences Entity**: Created with defaults for new users

### Domain Services
- **AuthenticationService**: `AuthenticateWithGoogle()`, `CreateSession()`
- **UserService**: `RegisterUser()` for new users

### Domain Events
- **UserRegistered**: Fired when new user completes first-time authentication
- **UserLoggedIn**: Fired on each successful authentication

### Session Management Approach
- **FastAPI Sessions**: Standard session middleware with Redis backend
- **Sliding Window**: 20-minute expiration with automatic extension on activity
- **Authentication Middleware**: Automatic route protection and session validation
- **Stateless Application**: No sticky sessions required, horizontally scalable
- **Key-Value Storage**: Extensible session data for future features

## Essential Use Cases

Following Alistair Cockburn's Essential Use Cases methodology, focusing on user intentions and goals:

### Use Case 1: First-Time User Authentication
**User Goal**: Gain secure access to the Tide application using Google credentials
**Level**: User Goal
**Primary Actor**: New User

**Main Success Scenario**:
1. User arrives at Tide application landing page
2. User recognizes need for secure authentication
3. User chooses Google as authentication provider
4. User grants necessary permissions to Tide application
5. User gains authenticated access to application
6. System creates User aggregate with Google AuthenticationProvider
7. System creates default NotificationPreferences
8. System creates FastAPI session with 20-minute sliding window
9. System directs user to pending questionnaire completion

**Extensions**:
- 4a. User denies permissions → User informed of required permissions and given option to retry
- 4b. Google service unavailable → User shown error message with retry option
- 5a. Authentication fails → User presented with troubleshooting options

### Use Case 2: Returning User Authentication
**User Goal**: Quickly regain access to personalized Tide application
**Level**: User Goal
**Primary Actor**: Returning User

**Main Success Scenario**:
1. User arrives at Tide application
2. User initiates sign-in process
3. User is redirected to Google OAuth
4. User authenticates with Google (may be automatic if already signed in)
5. System validates existing User aggregate
6. System creates new FastAPI session with sliding window expiration
7. User gains immediate access to their personalized application experience

**Extensions**:
- 4a. Google session expired → User re-authenticates with Google
- 4b. User has revoked permissions → User guided through re-authorization process
- 6a. Session expires during use → Middleware redirects to authentication

### Use Case 3: Session Management During Application Use
**User Goal**: Continue using application without interruption while maintaining security
**Level**: User Goal
**Primary Actor**: Active User

**Main Success Scenario**:
1. User actively uses application with valid session
2. Authentication middleware validates session on each request
3. Each request extends session expiration by 20 minutes (sliding window)
4. User continues seamless application experience
5. Session data persists across application server restarts/scaling

**Extensions**:
- 2a. Invalid/expired session → Middleware redirects to authentication page
- 4a. User idle for 20+ minutes → Session expires, next request redirects to login
- 5a. Redis unavailable → Graceful degradation with error handling

## User Stories

### Story 1: Sign In with Google Button
**As a** new user visiting the Tide application
**I want to** see a clear "Sign in with Google" option
**So that** I can easily understand how to access the application using my existing Google account

**Acceptance Criteria**:
- [ ] Prominent "Sign in with Google" button visible on landing page
- [ ] Button follows Google's branding guidelines and design standards
- [ ] Button is accessible (keyboard navigation, screen reader compatible)
- [ ] Loading state shown during authentication process
- [ ] Error states clearly communicated to user

**Session Integration**:
- Unauthenticated users can access public routes (landing page, login page)

### Story 2: Google OAuth Flow with Session Creation
**As a** user clicking "Sign in with Google"
**I want to** be securely redirected to Google's authentication page and have a session created
**So that** I can safely authenticate and maintain my logged-in state

**Acceptance Criteria**:
- [ ] Secure redirect to Google OAuth 2.0 authorization endpoint
- [ ] Proper OAuth scopes requested (profile, email, openid)
- [ ] State parameter included for CSRF protection
- [ ] FastAPI session created with Redis backend
- [ ] Session contains user_id and authentication metadata
- [ ] Session expires after 20 minutes of inactivity
- [ ] Error handling for network issues during redirect

**Session Data Structure**:
- user_id: UUID of authenticated user
- authenticated_at: timestamp of authentication
- auth_provider: "google"
- external_user_id: Google user identifier

### Story 3: Profile Information Capture with Session Storage
**As a** user completing Google authentication
**I want** my basic profile information automatically captured and session established
**So that** I have a personalized experience without manually entering details

**Acceptance Criteria**:
- [ ] User aggregate created with EmailAddress, DisplayName from Google
- [ ] ProfileImageUrl captured from Google profile (if available)
- [ ] Google external user ID stored in AuthenticationProvider value object
- [ ] User timezone detected and stored (defaults to UTC)
- [ ] Default NotificationPreferences entity created
- [ ] FastAPI session established with user_id and metadata
- [ ] Data stored securely using UserRepository

**Domain Model Alignment**:
- Creates User aggregate with all required attributes
- Creates AuthenticationProvider value object (ProviderName: "Google", ExternalUserId)
- Creates NotificationPreferences entity with defaults
- Publishes UserRegistered domain event

### Story 4: Middleware-Based Route Protection
**As a** user navigating the application
**I want** automatic authentication validation on protected routes
**So that** I'm securely redirected to login when my session expires without manual checks

**Acceptance Criteria**:
- [ ] Authentication middleware validates sessions on all protected routes
- [ ] Public routes (landing page, login, OAuth callback) accessible without authentication
- [ ] Invalid/expired sessions automatically redirect to authentication page
- [ ] Authenticated user context available to all protected route handlers
- [ ] No authentication logic required in individual route implementations
- [ ] Consistent authentication behavior across the entire application

**Middleware Responsibilities**:
- Session validation on each request to protected routes
- Automatic redirection for unauthenticated requests
- User context injection into request scope
- Public route exemption handling

### Story 5: Sliding Window Session Management
**As a** user actively using the application
**I want** my session to automatically extend while I'm active
**So that** I don't get logged out while using the application

**Acceptance Criteria**:
- [ ] Each authenticated request extends session by 20 minutes
- [ ] Session middleware automatically handles expiration extension
- [ ] User remains logged in during active use
- [ ] Session data persists across application server scaling
- [ ] Expired sessions redirect to authentication page
- [ ] Clear session expiration messaging to user

**Technical Implementation**:
- FastAPI session middleware with Redis backend
- Automatic session extension on each authenticated request
- Configurable session timeout (20 minutes)
- Middleware handles all session lifecycle management

### Story 6: Post-Authentication Flow with Automatic Protection
**As a** user who has successfully authenticated
**I want to** be directed to the appropriate next step with automatic route protection
**So that** I can begin using the Tide features securely without manual authentication checks

**Acceptance Criteria**:
- [ ] Middleware automatically protects all routes after authentication
- [ ] First-time users directed to questionnaire via `UserService.GetPendingQuestions()`
- [ ] Returning users with pending questions directed to questionnaire
- [ ] Users with completed questionnaires directed to main application
- [ ] UserLoggedIn domain event published
- [ ] Graceful logout functionality that clears session and redirects

**Session Integration**:
- Middleware provides user_id to all protected routes
- Session data available for personalizing user experience
- Logout clears session from Redis and redirects to public area

### Story 7: Error Handling and Session Recovery
**As a** user experiencing authentication or session issues
**I want** clear error messages and automatic recovery options
**So that** I can successfully access the application despite temporary problems

**Acceptance Criteria**:
- [ ] Clear error messages for expired sessions
- [ ] Automatic redirect to authentication on session expiration
- [ ] Graceful handling of Redis connection failures
- [ ] Support contact information for persistent issues
- [ ] No sensitive information exposed in error messages
- [ ] Fallback behavior when session backend unavailable

## Technical Requirements

### Authentication Middleware Requirements
- **Automatic Route Protection**: All routes protected by default except public routes
- **Session Validation**: Validate session on each protected request
- **User Context Injection**: Make authenticated user available to route handlers
- **Redirection Handling**: Automatic redirect to login for unauthenticated requests
- **Public Route Configuration**: Configurable list of routes that don't require authentication
- **Error Handling**: Graceful handling of session validation failures

### Session Management Requirements
- **FastAPI Sessions**: Use standard FastAPI session middleware
- **Redis Backend**: Store session data in Redis for scalability
- **Sliding Window**: 20-minute expiration with automatic extension
- **Stateless Design**: No sticky sessions, horizontally scalable
- **Key-Value Storage**: Support additional session data as needed
- **Security**: Secure session tokens and HTTPS-only cookies

### Security Requirements
- **OAuth 2.0 Implementation**: Follow RFC 6749 specification exactly
- **PKCE Support**: Implement Proof Key for Code Exchange for enhanced security
- **State Parameter**: Use cryptographically secure random state parameter
- **Session Security**: Secure session cookies with HttpOnly, Secure flags
- **HTTPS Only**: All authentication flows must use HTTPS
- **CSRF Protection**: Built into FastAPI session implementation

### Integration Requirements
- **Google API Console**: Project configured with proper OAuth credentials
- **Redirect URI**: Configured for both development and production environments
- **Scope Management**: Request minimal necessary scopes (profile, email, openid)
- **Rate Limiting**: Handle Google API rate limits gracefully
- **Token Management**: Store OAuth tokens in session data

## Architecture Approach

### Middleware-Based Authentication
- **Authentication Middleware**: Single point of authentication control
- **Route Protection**: Automatic protection for all routes except configured public routes
- **User Context**: Authenticated user information available in request scope
- **Redirection Logic**: Automatic redirect to authentication for invalid sessions

### Public Routes Configuration
- Landing page
- Authentication pages (login, OAuth callbacks)
- Static assets
- Health check endpoints
- API documentation

### Session Lifecycle Management
- **Creation**: Session created upon successful OAuth authentication
- **Validation**: Middleware validates session on each protected request
- **Extension**: Session expiration extended on each valid request (sliding window)
- **Cleanup**: Expired sessions automatically removed from Redis

### Configuration Requirements

#### Environment Variables
```bash
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URI=https://your-domain.com/auth/google/callback
SESSION_SECRET_KEY=cryptographically_secure_secret
REDIS_URL=redis://localhost:6379
SESSION_TIMEOUT_MINUTES=20
```

#### Public Routes Configuration
```python
PUBLIC_ROUTES = [
    "/",
    "/auth/login",
    "/auth/google",
    "/auth/google/callback",
    "/static/*",
    "/health",
    "/docs",
    "/openapi.json"
]
```

## Testing Requirements

### Unit Tests
- User aggregate creation and validation
- AuthenticationProvider value object validation
- UserService.RegisterUser() method
- AuthenticationService.AuthenticateWithGoogle() method
- Authentication middleware logic

### Integration Tests
- End-to-end OAuth flow with Google (using test accounts)
- UserRepository.save() operations
- Session management with Redis backend
- Middleware authentication protection behavior
- Session expiration and sliding window behavior
- Domain event handling and processing

### Security Tests
- Authentication middleware security
- Session security and expiration behavior
- CSRF protection validation
- OAuth state parameter validation
- Redirect URI validation
- Public route access without authentication

## Success Metrics

### Technical Metrics
- Authentication success rate > 98%
- Average authentication time < 5 seconds
- Session management reliability > 99.9%
- Middleware performance overhead < 10ms per request
- Zero security vulnerabilities in OAuth implementation

### User Experience Metrics
- User completion rate of authentication flow > 95%
- Time to complete first-time authentication < 30 seconds
- Users not experiencing unexpected logouts during active use
- Support ticket volume related to authentication issues < 1%

## Dependencies

### External Dependencies
- Google OAuth 2.0 API
- Redis server for session storage
- FastAPI session management libraries
- SSL/TLS certificate infrastructure

### Internal Dependencies
- Domain model implementation (User aggregate, repositories)
- PostgreSQL database for User persistence
- Redis session storage
- Domain event system
- Frontend authentication UI components

## Risk Assessment

### High-Risk Areas
- **Redis Downtime**: Session storage unavailability affecting all users
- **Middleware Performance**: Authentication overhead on every request
- **Session Security**: Implementation flaws in session management
- **Google API Changes**: Google modifying OAuth endpoints or requirements

### Mitigation Strategies
- Redis clustering and failover for high availability
- Performance testing of middleware under high load
- Regular security reviews of session and middleware implementation
- Monitoring of Google OAuth documentation updates

## Acceptance Criteria Summary

This feature is complete when:
- [ ] Users can successfully authenticate using Google OAuth 2.0
- [ ] Authentication middleware automatically protects all routes except public routes
- [ ] FastAPI sessions created with Redis backend and 20-minute sliding window
- [ ] User aggregate properly created with AuthenticationProvider value object
- [ ] Session expiration automatically redirects users to authentication page
- [ ] Domain events published for UserRegistered and UserLoggedIn
- [ ] Error scenarios handled gracefully with clear user feedback
- [ ] Security requirements fully implemented and tested
- [ ] Performance benchmarks met under load
- [ ] All automated tests pass

## Related Documentation

- Epic: User Profile Setup (`epic-user-profile-setup.md`)
- Domain Model: (`docs/wiki/domain-model.md`)
- Google OAuth 2.0 Documentation: https://developers.google.com/identity/protocols/oauth2
- FastAPI Sessions Documentation: https://fastapi-sessions.readthedocs.io/
- FastAPI Middleware Documentation: https://fastapi.tiangolo.com/tutorial/middleware/

---

**Next Steps**: Update CLAUDE.md with FastAPI session management and authentication middleware requirements, then proceed to Feature 2: Microsoft OAuth Authentication.