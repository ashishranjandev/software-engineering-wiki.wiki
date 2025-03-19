```mermaid
sequenceDiagram
    participant User
    participant SP as Service Provider (SP)
    participant IdP as Identity Provider (IdP)

    User->>SP: Access protected resource
    SP->>User: Redirect to IdP with <AuthnRequest>
    User->>IdP: Send <AuthnRequest>
    IdP->>User: Show login page
    User->>IdP: Submit credentials
    IdP->>IdP: Validate credentials
    IdP->>IdP: Generate <SAMLResponse> containing <Encrypted Assertion>
    IdP->>User: Redirect with <SAMLResponse>
    User->>SP: Send <SAMLResponse> with <Encrypted Assertion>
    SP->>SP: Verify <SAMLResponse> signature
    SP->>SP: Decrypt <Encrypted Assertion> using private key
    SP->>SP: Validate <SAML Assertion>
    SP->>User: Grant access to resource


```