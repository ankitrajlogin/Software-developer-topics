# Cross-Origin Session Cookies and Authentication - Complete Notes

# Overview

Many modern web applications are **cross-origin**.

Examples:

Development:

``` text
Frontend : http://localhost:3000
Backend  : http://localhost:8080
```

Production:

``` text
Frontend : https://app.example.com
Backend  : https://api.example.com
```

Although these are cross-origin, **the frontend still does NOT manually
attach session cookies**.

The browser is responsible for cookie management.

------------------------------------------------------------------------

# Same-Origin vs Cross-Origin

An origin consists of:

``` text
Origin = Protocol + Domain + Port
```

Example:

``` text
http://localhost:3000
```

Protocol = http

Domain = localhost

Port = 3000

Backend:

``` text
http://localhost:8080
```

Different port means different origin.

------------------------------------------------------------------------

# Actors

There are three participants.

## 1. Frontend

Responsibilities:

-   Calls fetch() or Axios.
-   Sends request body.
-   Uses credentials:"include" for cross-origin requests.
-   Never manually creates the Cookie header.

------------------------------------------------------------------------

## 2. Browser

Responsibilities:

-   Reads Set-Cookie response header.
-   Stores cookies.
-   Finds matching cookies.
-   Automatically attaches Cookie header.
-   Enforces SameSite, Secure and CORS rules.

------------------------------------------------------------------------

## 3. Backend

Responsibilities:

-   Authenticate username/password.
-   Create session.
-   Store session.
-   Return Set-Cookie.
-   Read Cookie header.
-   Lookup session.

------------------------------------------------------------------------

# Complete Login Flow

## React Login Code

``` javascript
async function login(){

    await fetch(
        "http://localhost:8080/login",
        {

            method:"POST",

            headers:{
                "Content-Type":"application/json"
            },

            credentials:"include",

            body:JSON.stringify({

                username:"ankit",
                password:"secret123"

            })

        }
    );

}
```

Notice:

``` javascript
credentials:"include"
```

This DOES NOT attach cookies.

It simply tells the browser:

"If cookies exist for this backend, they may be included."

------------------------------------------------------------------------

# Browser Sends Request

Your JavaScript only creates:

``` text
POST /login

username
password
```

Browser converts it into:

``` http
POST /login HTTP/1.1

Origin: http://localhost:3000

Content-Type: application/json
```

Since this is the first login there is no session cookie.

------------------------------------------------------------------------

# Backend Authentication

``` java
@PostMapping("/login")

public ResponseEntity<?> login(){

    User user = authenticate();

    String sessionId =
        UUID.randomUUID().toString();

    sessionStore.put(sessionId,user);

    Cookie cookie =
        new Cookie("SESSIONID",sessionId);

    response.addCookie(cookie);

}
```

------------------------------------------------------------------------

# Backend Response

``` http
HTTP/1.1 200 OK

Set-Cookie:

SESSIONID=ABC123;

HttpOnly;

Secure;

SameSite=None
```

Backend never touches browser storage.

It only returns Set-Cookie.

------------------------------------------------------------------------

# Browser Stores Cookie

Internally the browser performs:

``` cpp
receiveResponse(){

    if(response.hasHeader("Set-Cookie")){

        cookieDatabase.save(

            "localhost:8080",

            "SESSIONID",

            "ABC123"

        );

    }

}
```

Cookie database becomes:

``` text
localhost:8080

↓

SESSIONID=ABC123
```

No React code executes.

------------------------------------------------------------------------

# Next Request

Frontend:

``` javascript
fetch(

"http://localhost:8080/profile",

{

    credentials:"include"

});
```

Notice:

No Cookie header.

------------------------------------------------------------------------

# Browser Automatically Attaches Cookie

Internally:

``` cpp
prepareRequest(){

    cookies = cookieDatabase.find(

        "localhost:8080"

    );

    if(credentials=="include"){

        request.addHeader(

            "Cookie",

            cookies

        );

    }

}
```

Actual request:

``` http
GET /profile

Cookie:

SESSIONID=ABC123
```

------------------------------------------------------------------------

# Backend Reads Cookie

``` java
String sessionId =
request.getCookie("SESSIONID");

Session session =
sessionStore.get(sessionId);

User currentUser = session.getUser();
```

User is authenticated.

------------------------------------------------------------------------

# Why credentials:"include"?

Without it:

``` javascript
fetch("http://localhost:8080/profile");
```

Browser logic:

``` text
Cross Origin?

↓

YES

↓

Don't send cookies.
```

With it:

``` javascript
fetch("http://localhost:8080/profile",{

    credentials:"include"

});
```

Browser logic:

``` text
Cross Origin?

↓

YES

↓

Developer allows cookies?

↓

YES

↓

Cookie exists?

↓

YES

↓

Attach Cookie

↓

Send Request
```

------------------------------------------------------------------------

# Backend CORS Configuration

Frontend alone is not enough.

Backend must allow credentials.

Correct response:

``` http
Access-Control-Allow-Origin:

http://localhost:3000

Access-Control-Allow-Credentials:

true
```

Wrong:

``` http
Access-Control-Allow-Origin: *
```

Wildcard cannot be used with credentialed requests.

------------------------------------------------------------------------

# Can JavaScript Attach Cookie Header?

No.

This is blocked.

``` javascript
fetch("/profile",{

    headers:{

        Cookie:"SESSIONID=ABC123"

    }

});
```

Reason:

Cookie is a forbidden request header.

Only the browser can create it.

------------------------------------------------------------------------

# Can JavaScript Read Session Cookie?

Usually no.

Backend:

``` http
Set-Cookie:

SESSIONID=ABC123;

HttpOnly
```

JavaScript:

``` javascript
document.cookie
```

The HttpOnly session cookie is not accessible.

------------------------------------------------------------------------

# Browser Internal Workflow

``` text
Receive Response

↓

Set-Cookie?

↓

Save Cookie

↓

Later Request

↓

Find Matching Cookie

↓

Attach Cookie Header

↓

Send Request
```

------------------------------------------------------------------------

# Complete End-to-End Flow

``` text
React

↓

fetch(
login,
credentials:"include"
)

↓

Browser

↓

POST /login

↓

Backend

↓

Validate Password

↓

Generate Session

↓

Store Session

↓

Return Set-Cookie

↓

Browser

↓

Store Cookie

↓

User clicks Profile

↓

React

↓

fetch(
profile,
credentials:"include"
)

↓

Browser

↓

Lookup Cookie

↓

Attach Cookie

↓

GET /profile

↓

Backend

↓

Read Cookie

↓

Lookup Session

↓

Current User

↓

Controller Executes
```

------------------------------------------------------------------------

# Common Misconceptions

❌ Wrong:

"The frontend attaches the cookie."

✅ Correct:

"The frontend only starts the request. The browser automatically
attaches matching cookies."

------------------------------------------------------------------------

❌ Wrong:

"`credentials:'include'` manually sends cookies."

✅ Correct:

"It only gives the browser permission to include cookies on cross-origin
requests."

------------------------------------------------------------------------

❌ Wrong:

"The backend stores cookies inside Chrome."

✅ Correct:

"The backend sends a Set-Cookie header. The browser decides whether and
how to store it."

------------------------------------------------------------------------

# Key Takeaways

-   HTTP is stateless.
-   Sessions live on the backend.
-   Cookies live in the browser.
-   The backend creates sessions.
-   The backend sends Set-Cookie.
-   The browser stores cookies.
-   The browser automatically attaches cookies.
-   Frontend never manually creates the Cookie header.
-   For cross-origin requests, use credentials:"include" (or
    withCredentials:true in Axios).
-   Backend must enable CORS credentials.
-   Browser performs the final security checks before sending cookies.
