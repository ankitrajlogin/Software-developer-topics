# Session, Cookies and Authentication - Complete Notes

## 1. Introduction

Authentication answers **"Who are you?"**

When you log in using a username and password, the server verifies your
identity. However, after the login request finishes, HTTP is
**stateless**, meaning the server forgets who made the previous request.

To remember users across requests, web applications use **Sessions** and
**Cookies**.

------------------------------------------------------------------------

# 2. What is HTTP Stateless?

Each HTTP request is independent.

Example:

``` text
Request 1 -> POST /login
Request 2 -> GET /profile
Request 3 -> GET /orders
```

Without sessions, the server treats every request as coming from a
completely new client.

------------------------------------------------------------------------

# 3. Login Flow

## Step 1: User submits credentials

``` http
POST /login

{
  "username":"ankit",
  "password":"secret123"
}
```

## Step 2: Backend validates user

Pseudo code:

``` java
User user = database.find(username);

if(user == null)
    return 401;

if(!verifyPassword(password, user.passwordHash))
    return 401;
```

Passwords are **never stored in plain text**.

Instead:

``` text
User enters password
        ↓
Hash(password)
        ↓
Compare with stored hash
```

------------------------------------------------------------------------

# 4. What Happens After Login?

Instead of asking for the password on every request, the server creates
a **session**.

Example session:

``` text
Session ID : ABC123

Data

UserId : 10
Username : ankit
Role : ADMIN
Login Time : 10:30 AM
```

Only the **Session ID** is sent to the browser.

The actual user data remains on the server.

------------------------------------------------------------------------

# 5. Session Storage

Internally:

``` java
Map<String, Session> sessions;
```

Example:

``` text
ABC123
    ↓
{
  userId : 10
  username : ankit
  role : ADMIN
}
```

Large applications typically use:

-   Memory
-   Redis
-   Database

------------------------------------------------------------------------

# 6. Creating a Session

Pseudo code:

``` java
String sessionId = UUID.randomUUID().toString();

Session session = new Session();

session.userId = user.id;
session.role = user.role;

sessionStore.put(sessionId, session);
```

------------------------------------------------------------------------

# 7. Sending Session to Browser

The backend does **NOT** directly save anything in Chrome.

It sends an HTTP response header:

``` http
HTTP/1.1 200 OK

Set-Cookie:

SESSIONID=ABC123;
HttpOnly;
Secure;
SameSite=Lax
```

Pseudo code:

``` java
response.addCookie("SESSIONID", sessionId);
```

------------------------------------------------------------------------

# 8. Browser Stores Cookie

The browser internally performs:

``` cpp
if(response.hasHeader("Set-Cookie")){
    saveCookie();
}
```

Stored cookie:

``` text
SESSIONID = ABC123
```

No frontend JavaScript is required.

------------------------------------------------------------------------

# 9. Does Frontend Add Cookies?

Usually **No**.

Typical login code:

``` javascript
fetch("/login",{
    method:"POST",
    body:JSON.stringify({
        username,
        password
    })
});
```

The browser processes the `Set-Cookie` header automatically.

------------------------------------------------------------------------

# 10. Automatic Cookie Attachment

Next request:

``` javascript
fetch("/profile");
```

Internally the browser does:

``` cpp
loadCookie();

request.addHeader(
    "Cookie",
    "SESSIONID=ABC123"
);
```

Actual HTTP request:

``` http
GET /profile

Cookie:

SESSIONID=ABC123
```

------------------------------------------------------------------------

# 11. Backend Authentication

Backend reads the cookie:

``` java
String sessionId =
request.getCookie("SESSIONID");
```

Looks up session:

``` java
Session session =
sessionStore.get(sessionId);
```

If found:

``` text
Current User

↓

Ankit
```

------------------------------------------------------------------------

# 12. Authentication Middleware

Every request passes through middleware.

``` java
authenticate(request){

    sessionId = request.cookie("SESSIONID");

    if(sessionId == null)
        return 401;

    session = sessionStore.get(sessionId);

    if(session == null)
        return 401;

    request.currentUser = session.user;
}
```

Controllers can then use:

``` java
request.currentUser
```

instead of checking passwords again.

------------------------------------------------------------------------

# 13. Logout

``` java
sessionStore.remove(sessionId);

response.deleteCookie("SESSIONID");
```

Future requests fail because the session no longer exists.

------------------------------------------------------------------------

# 14. Browser Responsibilities

The browser automatically:

-   Receives `Set-Cookie`
-   Stores cookies
-   Finds matching cookies
-   Attaches them to future requests

Application JavaScript usually does **none** of these.

------------------------------------------------------------------------

# 15. Backend Responsibilities

Backend:

-   Validate username/password
-   Generate random Session ID
-   Store session
-   Send `Set-Cookie`
-   Read cookies
-   Lookup session
-   Authorize request

------------------------------------------------------------------------

# 16. Debugging

## Browser

### Network Tab

Login response:

``` http
Set-Cookie:
SESSIONID=ABC123
```

Later requests:

``` http
Cookie:
SESSIONID=ABC123
```

### Application → Cookies

    SESSIONID = ABC123

------------------------------------------------------------------------

# 17. Backend Breakpoints

Login:

    Login Endpoint
          ↓
    Validate Password
          ↓
    Generate Session ID
          ↓
    Store Session
          ↓
    Set-Cookie Header

Every request:

    Receive Request
          ↓
    Read Cookie
          ↓
    Lookup Session
          ↓
    Load User
          ↓
    Controller Executes

------------------------------------------------------------------------

# 18. Complete Request Flow

``` text
Browser
    |
POST /login
(username/password)
    |
    v
Backend
    |
Validate Password
    |
Generate Session
    |
Store Session
    |
Set-Cookie
    |
    v
Browser
    |
Store Cookie
    |
GET /profile
(Cookie Attached Automatically)
    |
    v
Backend
    |
Read Cookie
    |
Lookup Session
    |
Identify User
    |
Execute Controller
```

------------------------------------------------------------------------

# 19. Important Interview Questions

### Why not send password every request?

-   Slow
-   Insecure
-   Unnecessary

------------------------------------------------------------------------

### Why store only Session ID in Cookie?

Cookies can be modified by users.

Only a meaningless random identifier should be stored.

------------------------------------------------------------------------

### Why is Session ID random?

To prevent attackers from guessing another user's session.

------------------------------------------------------------------------

### Why HttpOnly?

JavaScript cannot access the cookie.

Helps reduce cookie theft through XSS.

------------------------------------------------------------------------

### Why Secure?

Cookie is sent only over HTTPS.

------------------------------------------------------------------------

### Why SameSite?

Helps protect against CSRF attacks.

------------------------------------------------------------------------

# 20. Key Takeaways

-   HTTP is stateless.
-   Sessions allow the server to remember users.
-   Cookies store only the Session ID.
-   The browser automatically stores and sends cookies.
-   The backend authenticates the user by looking up the Session ID.
-   Password verification happens only during login.
-   Every later request relies on the session, not the password.
