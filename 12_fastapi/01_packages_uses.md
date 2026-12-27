# FastAPI Repository — Package Notes for Interview & Exam

## 1. Overall Architecture

A typical FastAPI backend using the given packages can be understood as:

```text
                         Client
                           │
                           │ HTTP Request
                           ▼
                       Uvicorn
                    (ASGI Server)
                           │
                           ▼
                       FastAPI
                    (Web Framework)
                           │
             ┌─────────────┼─────────────┐
             ▼             ▼             ▼
          Pydantic      Security      Routes
        Validation      / Auth
             │             │
             │      ┌──────┴────────┐
             │      ▼               ▼
             │   Passlib        python-jose
             │      │               │
             │    bcrypt           JWT
             │
             ▼
         SQLAlchemy
           (ORM)
             │
             ▼
         psycopg2
      (PostgreSQL Driver)
             │
             ▼
        PostgreSQL
```

---

# 2. Main Packages — Must Know

These are the packages you should **definitely understand for an interview**.

| Package            | Version | Main Use                           |
| ------------------ | ------: | ---------------------------------- |
| `fastapi`          |  0.63.0 | Build REST APIs                    |
| `uvicorn`          |  0.13.4 | Run FastAPI application            |
| `starlette`        |  0.13.6 | Underlying ASGI web framework      |
| `pydantic`         |   1.8.1 | Request validation & serialization |
| `SQLAlchemy`       |  1.4.11 | ORM / database interaction         |
| `psycopg2`         |   2.8.6 | PostgreSQL database driver         |
| `passlib`          |   1.7.4 | Password hashing                   |
| `bcrypt`           |   3.2.0 | Password hashing algorithm         |
| `python-jose`      |   3.2.0 | JWT creation/verification          |
| `python-dotenv`    |  0.17.0 | Load `.env` configuration          |
| `python-multipart` |   0.0.5 | Form data / file upload            |
| `email-validator`  |   1.1.2 | Email validation                   |
| `requests`         |  2.25.1 | Call external APIs                 |
| `Jinja2`           |  2.11.3 | HTML template rendering            |
| `pytest`           |   6.2.3 | Testing                            |
| `pytest-cov`       |  2.11.1 | Test coverage                      |

---

# 3. FastAPI

### Package

```text
fastapi==0.63.0
```

### Purpose

FastAPI is the **main web framework** used to create APIs.

Example:

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id}
```

It provides:

* Routing
* Request handling
* Response handling
* Dependency Injection
* Validation integration
* OpenAPI documentation
* Swagger UI
* Async support

### If not used

The application cannot be a FastAPI application.

You would need another framework such as Flask or Django.

### Interview Answer

> FastAPI is the main web framework responsible for defining API endpoints, handling HTTP requests and responses, dependency injection, and integrating validation and automatic API documentation.

---

# 4. Uvicorn

### Package

```text
uvicorn==0.13.4
```

### Purpose

Uvicorn is an **ASGI server**.

It actually starts the FastAPI application and listens for HTTP requests.

```bash
uvicorn main:app --reload
```

Architecture:

```text
Client
  ↓
Uvicorn
  ↓
FastAPI
```

### Important Interview Point

**FastAPI ≠ Uvicorn**

FastAPI = Web framework

Uvicorn = ASGI server

### If not used

You need another ASGI server such as Hypercorn.

### Interview Answer

> Uvicorn is the ASGI server that runs the FastAPI application and handles incoming network connections.

---

# 5. Starlette

### Package

```text
starlette==0.13.6
```

### Purpose

FastAPI is built on top of Starlette.

Starlette provides low-level web functionality:

* HTTP request/response
* Routing
* Middleware
* WebSockets
* Background tasks
* ASGI functionality

```text
FastAPI
   ↓
Starlette
   ↓
ASGI
```

### If not used

FastAPI depends on Starlette, so removing it can break FastAPI.

### Interview Answer

> Starlette is the underlying ASGI toolkit used by FastAPI for HTTP handling, middleware, routing, WebSockets and other low-level web functionality.

---

# 6. Pydantic

### Package

```text
pydantic==1.8.1
```

### Purpose

Pydantic performs:

* Data validation
* Data parsing
* Serialization
* Schema definition

Example:

```python
class User(BaseModel):
    name: str
    age: int
    email: EmailStr
```

If the client sends:

```json
{
    "name": "Ankit",
    "age": "abc"
}
```

Pydantic rejects it because `age` should be an integer.

### If not used

You would have to manually validate every request.

### Interview Answer

> Pydantic provides type-based data validation and serialization. FastAPI uses Pydantic models to validate incoming request data and generate API schemas.

---

# 7. SQLAlchemy

### Package

```text
SQLAlchemy==1.4.11
```

### Purpose

SQLAlchemy is used for **database interaction and ORM**.

Example:

```python
user = db.query(User).filter(User.id == user_id).first()
```

Instead of writing raw SQL everywhere.

It provides:

* ORM
* Query construction
* Database sessions
* Transactions
* Connection management
* Model-to-table mapping

### Architecture

```text
FastAPI
   ↓
SQLAlchemy
   ↓
Database Driver
   ↓
PostgreSQL
```

### If not used

You could use raw SQL or another ORM/database library.

### Interview Answer

> SQLAlchemy provides the ORM and database abstraction layer. It allows the application to work with database tables through Python models and provides query and transaction management.

---

# 8. psycopg2

### Package

```text
psycopg2==2.8.6
```

### Purpose

`psycopg2` is the **PostgreSQL driver**.

It allows Python/SQLAlchemy to communicate with PostgreSQL.

```text
SQLAlchemy
     ↓
psycopg2
     ↓
PostgreSQL
```

### Important Difference

Do not say:

> SQLAlchemy is the PostgreSQL driver.

Correct:

> SQLAlchemy is the ORM/database toolkit and psycopg2 is the PostgreSQL driver.

### If not used

SQLAlchemy cannot use PostgreSQL through psycopg2. You need another PostgreSQL driver.

---

# 9. Passlib

### Package

```text
passlib==1.7.4
```

### Purpose

Used for **secure password hashing and verification**.

Example:

```python
pwd_context.hash(password)
```

Verify:

```python
pwd_context.verify(password, hashed_password)
```

Database stores:

```text
Password → Hash
```

not:

```text
Password → Plain Text
```

### If not used

You need another password hashing library.

Never store passwords directly.

### Interview Answer

> Passlib provides a convenient interface for securely hashing and verifying user passwords using algorithms such as bcrypt.

---

# 10. bcrypt

### Package

```text
bcrypt==3.2.0
```

### Purpose

bcrypt is the **password hashing algorithm/backend**.

Relationship:

```text
Passlib
   ↓
bcrypt
   ↓
Password Hash
```

### If not used

You can use another secure password hashing algorithm/backend.

### Interview Answer

> Passlib provides the password hashing interface, while bcrypt is the hashing algorithm used to generate and verify password hashes.

---

# 11. python-jose

### Package

```text
python-jose==3.2.0
```

### Purpose

Used for JWT authentication.

Typical login flow:

```text
Username + Password
        ↓
Validate credentials
        ↓
Create JWT
        ↓
Return token
```

Later:

```text
Request
   ↓
Authorization: Bearer <JWT>
   ↓
Decode JWT
   ↓
Validate
   ↓
Access API
```

### JWT contains information such as:

```json
{
    "sub": "123",
    "exp": 123456789
}
```

### If not used

You need another JWT/authentication library.

### Interview Answer

> python-jose is used to encode and decode JWTs and perform cryptographic signing and verification for token-based authentication.

---

# 12. python-dotenv

### Package

```text
python-dotenv==0.17.0
```

### Purpose

Loads configuration from `.env`.

Example:

```env
DATABASE_URL=postgresql://user:password@localhost/db
SECRET_KEY=my-secret
```

Python:

```python
from dotenv import load_dotenv

load_dotenv()
```

### Why?

Avoid hardcoding:

```python
DATABASE_PASSWORD = "password123"
```

### If not used

You can directly use environment variables provided by:

* Docker
* Kubernetes
* Linux
* Cloud platforms
* Secret managers

### Interview Answer

> python-dotenv is mainly useful for local development to load environment variables from a `.env` file. In production, secrets should generally come from environment variables or a dedicated secret-management system.

---

# 13. python-multipart

### Package

```text
python-multipart==0.0.5
```

### Purpose

Used for parsing:

```text
multipart/form-data
```

Commonly required for:

* File uploads
* Form submissions

Example:

```python
@app.post("/upload")
async def upload(file: UploadFile = File(...)):
    ...
```

### If not used

JSON APIs continue to work, but multipart form/file-upload functionality won't work.

### Interview Answer

> python-multipart is required by FastAPI when processing multipart form data, particularly file uploads and form fields.

---

# 14. email-validator

### Package

```text
email-validator==1.1.2
```

### Purpose

Validates email addresses.

Example:

```python
class User(BaseModel):
    email: EmailStr
```

### If not used

You could use:

```python
email: str
```

but proper email validation would not be available.

### Relationship

```text
Pydantic
   ↓
EmailStr
   ↓
email-validator
```

---

# 15. Requests

### Package

```text
requests==2.25.1
```

### Purpose

Used to make **outgoing HTTP requests** from your backend.

Example:

```python
response = requests.get(
    "https://external-api.com/users"
)
```

Architecture:

```text
FastAPI
   ↓
Requests
   ↓
External API
```

### If not used

You cannot use Requests for external API calls, but you can use alternatives such as `httpx`.

### Interview Point

Do not confuse:

```text
Uvicorn → Incoming HTTP
Requests → Outgoing HTTP
```

---

# 16. Jinja2

### Package

```text
Jinja2==2.11.3
```

### Purpose

HTML template engine.

Example:

```html
<h1>Hello {{ username }}</h1>
```

Useful if FastAPI renders HTML pages.

### If not used

If your application is purely REST API + JSON, Jinja2 is generally unnecessary.

---

# 17. MarkupSafe

### Package

```text
MarkupSafe==1.1.1
```

### Purpose

Supports safe handling/escaping of HTML markup.

It is primarily used by Jinja2.

```text
Jinja2
   ↓
MarkupSafe
```

### If not used

Jinja2 may stop working because it depends on it.

---

# 18. Pytest

### Package

```text
pytest==6.2.3
```

### Purpose

Testing framework.

Example:

```python
def test_user_creation():
    response = client.post("/users")
    assert response.status_code == 201
```

Run:

```bash
pytest
```

### If not used

Application still runs, but you lose automated pytest-based testing.

### Interview Answer

> Pytest is used to implement and execute automated unit and integration tests.

---

# 19. Coverage

### Package

```text
coverage==5.5
```

### Purpose

Measures how much application code is executed by tests.

Example:

```text
100 lines of code
80 executed by tests

Coverage = 80%
```

### If not used

Tests can still run, but coverage information won't be available.

---

# 20. pytest-cov

### Package

```text
pytest-cov==2.11.1
```

### Purpose

Integrates pytest with coverage.

```bash
pytest --cov
```

Relationship:

```text
pytest
   ↓
pytest-cov
   ↓
coverage
```

### If not used

Pytest still works, but coverage reporting through pytest isn't available.

---

# 21. Security/Cryptography Dependencies

These packages support authentication and cryptographic functionality.

| Package       | Use                         |
| ------------- | --------------------------- |
| `bcrypt`      | Password hashing            |
| `passlib`     | Password hashing interface  |
| `python-jose` | JWT                         |
| `rsa`         | RSA cryptography            |
| `ecdsa`       | Elliptic-curve cryptography |
| `pyasn1`      | ASN.1 encoding/structures   |
| `cffi`        | Interface with C libraries  |
| `pycparser`   | Parses C code, used by CFFI |

Conceptually:

```text
Authentication
      │
 ┌────┴─────┐
 │          │
Password    JWT
 │          │
Passlib   python-jose
 │
bcrypt
 │
cffi
 │
pycparser
```

Some of these are **transitive dependencies**, meaning your application may never directly import them.

---

# 22. HTTP/Networking Dependencies

These packages support HTTP communication.

| Package    | Purpose                                        |
| ---------- | ---------------------------------------------- |
| `requests` | High-level HTTP client                         |
| `urllib3`  | HTTP connection functionality used by Requests |
| `certifi`  | Trusted CA certificates                        |
| `chardet`  | Character encoding detection                   |
| `idna`     | Internationalized domain names                 |
| `h11`      | HTTP/1.1 protocol implementation               |

Relationship:

```text
Application
     ↓
 requests
     ↓
 urllib3
 ┌───┼────┐
 ↓   ↓    ↓
idna certifi chardet
```

And:

```text
Uvicorn
   ↓
 h11
   ↓
HTTP/1.1
```

---

# 23. SQLAlchemy Supporting Package

### greenlet

```text
greenlet==1.0.0
```

Provides lightweight execution contexts.

It can be used by SQLAlchemy, particularly in asynchronous/synchronous bridging scenarios.

Usually you don't directly write application code using it.

---

# 24. CLI and Tooling Dependencies

## Click

```text
click==7.1.2
```

Used to build command-line interfaces.

Example:

```bash
python manage.py create-user
```

---

## colorama

```text
colorama==0.4.4
```

Provides colored terminal output, particularly on Windows.

---

## pluggy

```text
pluggy==0.13.1
```

Plugin system used heavily by pytest.

```text
pytest
  ↓
pluggy
  ↓
plugins
```

---

## iniconfig

```text
iniconfig==1.1.1
```

Used to read INI-style configuration files.

Mainly a testing/tooling dependency in this stack.

---

## toml

```text
toml==0.10.2
```

Used for reading/writing TOML configuration.

---

# 25. Python Compatibility Dependencies

## six

```text
six==1.15.0
```

Historically used for Python 2/3 compatibility.

Modern Python projects generally don't need it directly.

---

## typing-extensions

```text
typing-extensions==3.7.4.3
```

Provides typing features for Python versions where those features weren't available in the standard library.

---

# 26. Package Management Dependencies

## packaging

```text
packaging==20.9
```

Used for:

* Version parsing
* Dependency requirement handling
* Package metadata

Example:

```text
1.9 < 1.10 < 2.0
```

---

## pyparsing

```text
pyparsing==2.4.7
```

Used for parsing structured text and is a dependency of some Python tooling/packages.

---

# 27. File/System Dependencies

## atomicwrites

```text
atomicwrites==1.4.0
```

Provides atomic file-writing operations.

Instead of potentially leaving a partially written file:

```text
Write file
   ↓
Application crashes
   ↓
Corrupted file
```

atomic writing conceptually does:

```text
Write temporary file
        ↓
Write completes
        ↓
Replace original
```

Mostly a supporting/tooling dependency in this project.

---

# 28. Other Supporting Packages

### attrs

```text
attrs==20.3.0
```

Simplifies creation of Python classes and data structures.

Often a dependency of other packages.

---

### dnspython

```text
dnspython==2.1.0
```

Provides DNS functionality.

Can be used by email validation and networking-related functionality.

---

### py

```text
py==1.10.0
```

Older pytest ecosystem dependency.

---

# 29. Complete Package Classification

For exam preparation, remember the packages in these groups.

## A. Web/API

```text
fastapi
uvicorn
starlette
pydantic
```

**Remember:**

```text
Uvicorn → FastAPI → Starlette
                  ↓
               Pydantic
```

---

## B. Database

```text
SQLAlchemy
psycopg2
greenlet
```

**Remember:**

```text
FastAPI
   ↓
SQLAlchemy
   ↓
psycopg2
   ↓
PostgreSQL
```

---

## C. Authentication/Security

```text
passlib
bcrypt
python-jose
rsa
ecdsa
pyasn1
cffi
pycparser
```

**Remember:**

```text
Password → Passlib → bcrypt → Hash

JWT → python-jose → Crypto libraries
```

---

## D. Configuration

```text
python-dotenv
```

**Purpose:**

```text
.env → Environment Variables → Application
```

---

## E. File/Form

```text
python-multipart
```

**Purpose:**

```text
Form data
File upload
multipart/form-data
```

---

## F. External APIs

```text
requests
urllib3
certifi
chardet
idna
```

---

## G. HTML Templates

```text
Jinja2
MarkupSafe
```

---

## H. Testing

```text
pytest
pytest-cov
coverage
pluggy
iniconfig
```

---

## I. Python/Package Utilities

```text
attrs
packaging
pyparsing
six
typing-extensions
toml
py
atomicwrites
colorama
```

---

# 30. Most Important "What If I Don't Use It?" Table

| Package          | What happens if not used?                          |
| ---------------- | -------------------------------------------------- |
| FastAPI          | Need another web framework                         |
| Uvicorn          | Need another ASGI server                           |
| Starlette        | FastAPI dependency breaks                          |
| Pydantic         | Manual validation / FastAPI functionality affected |
| SQLAlchemy       | Need another DB layer/raw SQL                      |
| psycopg2         | Need another PostgreSQL driver                     |
| Passlib          | Need another password hashing library              |
| bcrypt           | Need another password hashing algorithm            |
| python-jose      | Need another JWT library                           |
| python-dotenv    | Need another configuration mechanism               |
| python-multipart | File/form multipart support unavailable            |
| email-validator  | Email validation unavailable                       |
| requests         | Need another HTTP client                           |
| Jinja2           | Server-side HTML templates unavailable             |
| pytest           | No pytest-based automated testing                  |
| coverage         | No code coverage measurement                       |
| pytest-cov       | No pytest-integrated coverage                      |
| MarkupSafe       | Jinja2 dependency affected                         |
| urllib3          | Requests dependency affected                       |
| certifi          | HTTPS CA bundle functionality affected             |
| h11              | Uvicorn HTTP stack affected                        |
| pluggy           | Pytest plugin infrastructure affected              |
| others           | Usually transitive/supporting dependencies         |

---

# 31. Direct vs Transitive Dependencies

This is **very important for interviews**.

### Direct dependency

A package that your application intentionally uses.

Example:

```python
from fastapi import FastAPI
```

Therefore:

```text
fastapi
```

is a direct dependency.

---

### Transitive dependency

A package installed because another package requires it.

Example:

```text
FastAPI
   ↓
Starlette
   ↓
h11
```

You may never write:

```python
import h11
```

but it can still be installed.

Therefore:

> **Do not assume every package in `requirements.txt` is directly used by the application.**

---

# 32. Interview Question: Why are there 30+ packages?

### Answer

> "The requirements file contains both direct and transitive dependencies. Direct dependencies are packages that the application explicitly uses, such as FastAPI, Pydantic, SQLAlchemy, psycopg2, Passlib and python-jose. Other packages such as h11, urllib3, certifi, pluggy and pycparser are supporting dependencies required by those libraries."

---

# 33. Interview Question: Can I delete unused packages?

### Correct Answer

> "I wouldn't delete them blindly. First I would inspect the dependency tree and identify whether another installed package requires them. If a package is truly unused and isn't required transitively, I can remove it and regenerate or update the dependency lock file."

---

# 34. Interview Question: Why pin versions?

Example:

```text
fastapi==0.63.0
```

instead of:

```text
fastapi
```

### Reason

Without pinning:

```text
Today:
FastAPI 0.63

Later:
FastAPI 0.XX
```

A newer version might introduce:

* Breaking changes
* Dependency conflicts
* Different behavior

Pinning gives reproducibility.

### Interview Answer

> "Version pinning makes builds reproducible and prevents unexpected dependency upgrades from changing application behavior."

---

# 35. Important Observation About This Repository

These versions are **legacy versions**.

For example:

```text
FastAPI     0.63.0
Pydantic    1.8.1
SQLAlchemy  1.4.11
Uvicorn     0.13.4
Pytest      6.2.3
```

Therefore, if you're explaining this repository in an interview, say:

> "This is an older FastAPI stack. I would understand the dependency architecture from this project, but for a new application I would review current compatible versions rather than blindly using these pinned versions."

This shows that you understand both the **existing system** and **modern dependency management**.

---

# 36. One-Minute Revision Sheet

If you have only one minute before an interview, remember this:

```text
FASTAPI
│
├── Uvicorn
│     └── ASGI Server
│
├── Starlette
│     └── HTTP / Middleware / Routing
│
├── Pydantic
│     └── Validation / Serialization
│
├── SQLAlchemy
│     └── ORM / DB Layer
│           └── psycopg2
│                 └── PostgreSQL
│
├── Authentication
│     ├── Passlib
│     │     └── bcrypt
│     │           └── Password Hash
│     │
│     └── python-jose
│           └── JWT
│
├── python-dotenv
│     └── Environment Configuration
│
├── python-multipart
│     └── File Upload / Forms
│
├── requests
│     └── External HTTP APIs
│
├── Jinja2
│     └── HTML Templates
│
└── Testing
      ├── pytest
      ├── pytest-cov
      └── coverage
```

### The five distinctions you should never get wrong

**1. FastAPI vs Uvicorn**

> FastAPI = framework; Uvicorn = server.

**2. SQLAlchemy vs psycopg2**

> SQLAlchemy = ORM/database toolkit; psycopg2 = PostgreSQL driver.

**3. Passlib vs bcrypt**

> Passlib = hashing interface; bcrypt = hashing algorithm.

**4. Pydantic vs SQLAlchemy**

> Pydantic = API/request data validation; SQLAlchemy = database models/data access.

**5. Requests vs Uvicorn**

> Requests = outgoing HTTP calls; Uvicorn = incoming HTTP server.

These five distinctions alone cover a large portion of the **"explain your FastAPI project"** package/dependency questions in interviews.
