# Welcome to the Concrete wiki!


## Authentication

### Flows

#### Get token, without 2FA enabled:
```mermaid
sequenceDiagram
    participant Client
    participant Service
    Client->>+Service: GET: /auth/token AUTH: BASIC
    Service->>+DB: findUser()
    DB->>-Service: res: user
    Service->>Service: Check 2FA enabled status?
    Service->>Service: Generate tokens
    Service->>+DB: addRefreshToken()
    DB->>-Service: res:
    Service->>-Client: 200: token+refreshToken
```

#### Get token, with 2FA enabled:
```mermaid
sequenceDiagram
    participant Client
    participant Service
    Client->>+Service: GET: /auth/token AUTH: BASIC
    Service->>+DB: findUser()
    DB->>-Service: res: user
    Service->>Service: Check 2FA enabled status?
    Service->>+DB: addAuthSession()
    DB->>-Service: res: sessionId
    Service->>Client: 200: nextStep: 2FA + sessionId
    Client->>Service: GET: /auth/authSession/:sessionId/token AUTH: BEARER/TOTP
    Service->>+DB: findAuthSession()
    DB->>-Service: res: authSession
    Service->>Service: Validate authSession?
    Service->>Service: Generate tokens
    Service->>+DB: addRefreshToken()
    DB->>-Service: res:
    Service->>-Client: 200: token+refreshToken
```

#### Enable 2FA:
```mermaid
sequenceDiagram
    participant Client
    participant Service
    Client->>+Service: GET: /user/:userId/generate2fa AUTH: BEARER/JWT
    Service->>+DB: findUser()
    DB->>-Service: res: user
    Service->>Service: Generate secrete
    Service->>+DB: updateUser()
    DB->>-Service: res: user
    Service->>Client: 200: secret+QR-code
    Client->>Service: POST: /user/:userId/enable2fa/:token AUTH: BEARER/JWT
    Service->>+DB: findUser()
    DB->>-Service: res: user
    Service->>Service: Validate 2FA
    Service->>+DB: updateUser()
    DB->>-Service: res: user
    Service->>-Client: 200: OK
```
