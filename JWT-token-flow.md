# JWT token normal flow

- Details of this process are documented from the root-level readme in more detail, but this
gives a general overview in one chart.
- NOTE: CSRF tokens are not explicitly shows, but they are implied and should be used for all non-GET actions such as POST, PUT, DELETE and PATCH (as well as HEAD requests).
  - CSRF token is included in the response GET actions to the web site for the user's session. It would be sent with actions such as displaying forms to be filled or pages that load from the site.
  - When the user submits the form to non-GET, non-HEAD or non-OPTION requests that take actions, the CSRF token is sent along with the data (such as a form submission, etc).  The receiving server verifies the CSRF token before allowing any actions.  This prevents third party web sites from hijacking the user's session to carry out their own nefarious actions such as changing their data or deleting their data based on a logged in session that already exists in their browser.  This works because the CSRF token is not known to 3rd party sites and is a not guessable.  The CSRF token is sent in response (and request) headers as `x-csrf-token`.
  - The tokens are sent and verified as part of `csrf.ts` middleware on the backend. 

<code>```mermaid
graph TD;
  subgraph Client["User (Browser/Client)"]
    A1(Signup or Signin Request)
    A2(Use Access Token for GraphQL)
    A3(Refresh Token Request)
    A4(Sign Out Request)
  end

  subgraph Server["Apollo Server"]
    B1(/apollo-signup or /apollo-signin)
    B2(Validate Credentials)
    B3(Generate Access & Refresh Tokens)
    B4(Store Refresh Token in Redis)
    B5(Set or Update HTTP-only Cookies)
    B6(GraphQL API Request)
    B7(Validate Access Token)
    B8(/apollo-refresh)
    B9(Validate Refresh Token in Redis)
    B10(Generate New Tokens)
    B12(/apollo-signout)
    B13(Blacklist Access Token in Redis)
    B14(Remove Refresh Token from Redis)
    B15(Delete Cookies)
  end

  A1 --> B1 --> B2 --> B3 --> B4
  A3 --> B8 --> B9 -->|Valid| B10 --> B4

  B4 --> B5 --> A2

  A2 --> B6 --> B7
  B7 -->|Valid| C1(Authorized Response)
  B7 -->|Expired| A3

  A4 --> B12 --> B13 --> B14 --> B15 --> D1(Session Ended)

  C1 --> A2
</code>
