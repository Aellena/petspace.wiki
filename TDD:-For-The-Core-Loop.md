```mermaid

sequenceDiagram
    Mobile ->> Backend: "Email and Pass to REgister"
    Backend ->> Mobile: "Token to use for auth"

    Mobile ->> Backend: "Send profile data for the pet owner"
    Mobile ->> Backend: "Send profile data for the pet"

    Mobile ->> Backend: "Request matches"

    Backend ->> Mobile: "A list of matchwes"

    Mobile ->> Backend: "Send a confirmation or rejection"

    Backend ->> Mobile: "Contact information email"

```