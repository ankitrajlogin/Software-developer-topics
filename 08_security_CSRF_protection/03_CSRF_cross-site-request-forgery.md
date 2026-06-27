# Complete Notes on CSRF (Cross-Site Request Forgery)

---

# Table of Contents

1. What is CSRF?
2. Why Does CSRF Exist?
3. How Session Authentication Works
4. Browser Behavior with Cookies
5. How CSRF Attack Works
6. Why Backend Cannot Detect CSRF
7. CSRF Token Solution
8. Backend Flow
9. Frontend Flow
10. Why Attacker Cannot Send CSRF Token
11. Same-Origin Policy (SOP)
12. Where is CSRF Token Stored?
13. Why Cookies Behave Differently
14. Why Don't Cookies Work Like Local Storage?
15. JWT vs Cookies
16. Spring Security CSRF Workflow
17. Complete Pseudocode
18. Summary

---

# 1. What is CSRF?

**CSRF (Cross-Site Request Forgery)** is an attack where a malicious website tricks a user's browser into sending a request to another website where the user is already authenticated.

The important point is:

* The attacker **does not steal your password**.
* The attacker **does not steal your session cookie**.
* The attacker **tricks your browser into using your existing authenticated session.**

Example:

```
You login to bank.com

↓

Browser stores SESSIONID cookie

↓

You visit evil.com

↓

evil.com submits a request to bank.com

↓

Browser automatically attaches your SESSIONID

↓

bank.com believes the request came from you
```

---

# 2. Why Does CSRF Exist?

CSRF exists because browsers automatically send cookies.

The browser follows this rule:

```
If request is going to bank.com

↓

Automatically attach all cookies belonging to bank.com
```

This automatic behavior is convenient but creates the possibility of CSRF attacks.

---

# 3. Normal Session Authentication

## Step 1 - Login

Frontend sends

```
POST /login

username=ankit
password=123
```

Backend

```
Check database

↓

User found

↓

Generate Session ID

↓

Store session

↓

Return cookie
```

Response

```
Set-Cookie:

SESSIONID=A1B2C3D4
```

Browser stores

```
Cookies

SESSIONID=A1B2C3D4
```

---

## Step 2 - Future Requests

User requests

```
GET /profile
```

Browser automatically sends

```
Cookie:

SESSIONID=A1B2C3D4
```

Backend

```
Read SessionID

↓

Find Session

↓

User = Ankit

↓

Authenticated
```

No login is required again.

---

# 4. Browser Behavior with Cookies

Many developers think JavaScript sends cookies.

It does NOT.

The browser sends cookies automatically.

Example

```
fetch("/profile")
```

Actual HTTP request

```
GET /profile

Cookie:

SESSIONID=A1B2C3D4
```

You never write

```javascript
headers:{
   Cookie:"SESSIONID=A1B2C3D4"
}
```

The browser adds it.

---

# 5. How CSRF Attack Works

Suppose you are logged into

```
https://bank.com
```

Now you visit

```
https://evil.com
```

evil.com contains

```html
<form action="https://bank.com/transfer" method="POST">

<input name="to" value="attacker">

<input name="amount" value="100000">

</form>

<script>
document.forms[0].submit();
</script>
```

Browser sends

```
POST /transfer

Cookie:

SESSIONID=A1B2C3D4

to=attacker

amount=100000
```

Backend sees

```
SESSIONID=A1B2C3D4

↓

Authenticated User

↓

Transfer Money
```

The attack succeeds.

---

# 6. Why Backend Cannot Detect It

Backend receives

```
POST /transfer

Cookie:

SESSIONID=A1B2C3D4
```

Everything looks correct.

Backend cannot determine

```
Was request made by

✔ bank.com

or

✘ evil.com
```

The cookie is identical in both cases.

---

# 7. CSRF Token Solution

The idea is simple.

Authentication alone is not enough.

We also need proof that the request originated from our own application.

Backend creates

```
SESSIONID=A1B2C3

CSRF=XYZ789
```

Stores

```
Session

↓

User

↓

CSRF Token
```

Every session gets a unique token.

---

# 8. Backend Workflow

Login

```
Generate Session ID

↓

Generate CSRF Token

↓

Store both in Session

↓

Return Session Cookie
```

Later

```
GET /form

↓

Backend reads Session

↓

Find CSRF Token

↓

Embed CSRF Token into page
```

---

# 9. Frontend Workflow

For traditional HTML

```html
<form>

<input
type="hidden"
name="_csrf"
value="XYZ789">

</form>
```

Browser submits

```
Cookie

+

CSRF Token
```

For React

```javascript
const response=await fetch("/csrf",{
credentials:"include"
});

const token=response.token;
```

Store

```javascript
let csrfToken=token;
```

Every request

```javascript
fetch("/payment",{

method:"POST",

credentials:"include",

headers:{
"X-CSRF-TOKEN":csrfToken
}

})
```

Browser automatically sends

```
Cookie
```

Frontend manually sends

```
CSRF Token
```

---

# 10. Why Attacker Cannot Send CSRF Token

Attacker can create

```html
<form action="https://bank.com/transfer">
```

But attacker does NOT know

```
XYZ789
```

Attacker only knows

```
POST /transfer
```

Backend compares

```
Expected

XYZ789

Received

Nothing

↓

Reject
```

---

# 11. Same-Origin Policy (SOP)

This is the real reason CSRF tokens are safe.

Browser storage is isolated by origin.

Example

```
bank.com

↓

localStorage

csrf=XYZ789
```

Another website

```
evil.com
```

Cannot read

```
bank.com's localStorage
```

Browser blocks it.

Example

```javascript
localStorage.getItem("csrf")
```

On bank.com

```
XYZ789
```

On evil.com

```
null
```

Every website gets its own isolated storage.

---

# 12. Where Can CSRF Token Be Stored?

Possible locations

### Hidden Input

```html
<input
type="hidden"
name="_csrf"
value="XYZ789">
```

---

### Meta Tag

```html
<meta name="_csrf"
content="XYZ789">
```

---

### JavaScript Memory

```javascript
const csrfToken="XYZ789";
```

---

### Cookie

```
XSRF-TOKEN
```

Very common in Angular and Spring Security.

---

### Local Storage

```javascript
localStorage.setItem(
"csrf",
"XYZ789"
)
```

Possible but less common.

---

# Important Point

Security does NOT come from localStorage.

Security comes from

```
Same-Origin Policy
```

Only the website that owns the origin can read its storage.

---

# 13. Why Browser Automatically Sends Cookies

Cookies are browser-managed.

Browser knows

```
Cookie belongs to

bank.com

↓

Whenever request goes to bank.com

↓

Attach Cookie
```

Browser has NO idea about

```
CSRF Token
```

CSRF Token is application data.

Therefore browser never sends it automatically.

Your JavaScript sends it.

---

# 14. Why Don't Cookies Behave Like Local Storage?

This is a very common question.

Suppose cookies worked like localStorage.

Then

```javascript
const session=

localStorage.getItem(
"SESSION"
);

fetch("/profile",{

headers:{
SESSION:session
}

})
```

Attacker cannot read

```
bank.com's localStorage
```

Therefore

```
No CSRF
```

This idea is actually used in many modern APIs.

---

# Why Was Cookie Designed This Way?

Because cookies are much older than modern JavaScript.

Early websites had

```
HTML Forms

↓

Browser

↓

Automatic Cookies

↓

Server
```

No React

No Angular

No Vue

No fetch()

Automatic cookies made traditional websites simple.

Changing browser behavior today would break millions of existing websites.

---

# 15. JWT vs Cookies

## Session Cookie Authentication

```
Login

↓

Browser stores Cookie

↓

Browser automatically sends Cookie

↓

Need CSRF Protection
```

Advantages

* HttpOnly cookies cannot be read by JavaScript.
* Better protection against token theft through XSS.
* Very convenient for server-rendered applications.

Disadvantages

* Vulnerable to CSRF unless protected.

---

## JWT Authentication

```
Login

↓

Frontend stores JWT

↓

Frontend manually sends

Authorization Header

↓

No CSRF
```

Example

```javascript
fetch("/api",{

headers:{
Authorization:
"Bearer "+jwt
}

})
```

Advantages

* No automatic authentication.
* CSRF attacks are generally not possible.

Disadvantages

* If stored in localStorage, XSS can steal the token.
* Requires careful token storage and refresh strategies.

---

# 16. Spring Security CSRF Workflow

```
Login

↓

Spring creates Session

↓

Spring generates CSRF Token

↓

Store CSRF Token

↓

Frontend receives Token

↓

POST Request

↓

Cookie (Automatic)

+

CSRF Token (Manual)

↓

CsrfFilter

↓

Compare Tokens

↓

Match

↓

Controller Executes
```

If tokens don't match

```
403 Forbidden
```

Controller is never called.

---

# 17. Complete Pseudocode

## Backend Login

```java
login(){

    user=database.find(username);

    if(passwordMatches){

        sessionId=random();

        csrf=random();

        sessionStore.put(

            sessionId,

            {

                user:user,

                csrf:csrf

            }

        );

        response.setCookie(

            "SESSIONID",

            sessionId

        );

    }

}
```

---

## Backend Validation

```java
POST /transfer

sessionId=request.cookie(
"SESSIONID"
);

session=sessionStore.get(
sessionId
);

received=request.header(
"X-CSRF-TOKEN"
);

if(received!=session.csrf){

    reject();

}

transferMoney();
```

---

## Frontend

```javascript
const response=

await fetch("/csrf",{

credentials:"include"

});

const csrf=response.token;

fetch("/payment",{

method:"POST",

credentials:"include",

headers:{

"X-CSRF-TOKEN":

csrf

}

});
```

---

# 18. Important Interview Questions

### Q1. Why does CSRF happen?

Because browsers automatically send cookies.

---

### Q2. Who sends cookies?

Browser.

Not JavaScript.

---

### Q3. Who sends the CSRF Token?

Frontend JavaScript or HTML form.

Not the browser.

---

### Q4. Why can't evil.com send the CSRF Token?

Because it cannot read bank.com's data due to the Same-Origin Policy.

---

### Q5. Is the CSRF Token unique?

Yes.

Usually

* One token per session.
* Different users have different tokens.
* New login usually creates a new token.

---

### Q6. Where is CSRF Token stored?

Possible locations

* Hidden HTML input
* Meta tag
* JavaScript memory
* Cookie (`XSRF-TOKEN`)
* Local Storage (less common)

---

### Q7. Does localStorage itself provide security?

No.

The security comes from the browser's Same-Origin Policy, which isolates storage for different origins.

---

### Q8. Why don't we simply stop automatic cookies?

Because millions of traditional websites depend on browsers automatically sending cookies.

Changing this behavior would break the existing web.

---

# Final Summary

```
SESSION COOKIE

Browser automatically sends it

↓

Authentication

↓

CSRF possible

↓

Need CSRF Token



CSRF TOKEN

Generated by Backend

↓

Stored with Session

↓

Frontend reads it

↓

Frontend manually sends it

↓

Backend verifies it

↓

Attack prevented



JWT

Stored by Frontend

↓

Frontend manually sends Authorization Header

↓

No automatic authentication

↓

No CSRF

↓

Must protect against XSS
```

---

# Key Takeaways

1. Cookies are browser-managed and are automatically attached to requests.
2. CSRF exists because browsers automatically send authentication cookies.
3. The browser does **not** automatically send CSRF tokens.
4. CSRF tokens are generated by the backend and manually included by the frontend.
5. The Same-Origin Policy prevents one website from reading another website's storage.
6. Every authenticated session typically has its own CSRF token.
7. Traditional session-based applications require CSRF protection.
8. Bearer token (JWT) authentication avoids CSRF because authentication headers are manually added by the frontend, but it introduces different security considerations such as protecting tokens from XSS.
