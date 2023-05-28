## Communication Pattern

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


## BackEnd Design

API Endpoints
- POST: Login
- POST: Regsiter
- POST: UserPRofile
- POST: PetPRofile
- GET: List of MAtches
- POST: MatchAcceptReject


Models
- Users
- UserProfile
- UserPets
- UserPetProfile
- Matches (does this need to be persistant?)
- AcceptOrRejectMatch


## Mobile Design

```mermaid
flowchart TD
    Landing --> Login
    Landing --> Register

    UserPage --> UserProfile
    UserPage --> AddPet --> AddPetPRofile
    UserPage --> ManagePets

    Matches 

    MessageMatchesPage
```