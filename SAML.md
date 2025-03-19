```mermaid
graph TD;
    User(User) -->|AuthnRequest| IdP[Okta Identity Provider]
    IdP -->|SAML Response| SP1[HR Portal]
    IdP -->|SAML Response| SP2[Service Provider 2]
    IdP -->|SAML Response| SP3[Service Provider 3]

    subgraph Organization
        SP1
        SP2
        SP3
    end

```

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
    SP->>SP: Decrypt <Encrypted Key> using private key to get Symmetric Key
    SP->>SP: Decrypt <Encrypted Assertions> using Symmetric Key
    SP->>SP: Validate <SAML Assertion>
    SP->>User: Grant access to resource


```