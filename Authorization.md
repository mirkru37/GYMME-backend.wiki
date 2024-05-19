# Client auth
For the client authentication we use api-key, that is sha265 encrypted text with base64. It will not serve any information except caller identity.

Api keys will be configured in AWS secret manager and filtered on middleware, if given key is absent 404 response will be returned.

```mermaid
sequenceDiagram
    participant Client
    participant Auth_Middleware
    participant Server
    participant AWS_Secrets_Manager

    Client->>Auth_Middleware: Send API request
    Auth_Middleware->>AWS_Secrets_Manager: Retrieve API key
    alt API key is present
        Auth_Middleware-->>Server: process request
        Server-->>Client: Response
    else API key is invalid
        Auth_Middleware-->>Client: Return 404 error
    end
```