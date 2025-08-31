# API Endpoints

| Method | Path               | Description                             |
|--------|--------------------|-----------------------------------------|
| [GET](#get-ping)    | `/ping`            | Health check                            |
| [POST](#post-handshake)   | `/handshake`       | Performs handshake operation            |
| [POST](#post-digital-signature)   | `/digital-signature` | Create or verify digital signatures   |
| [GET](#get-get-key)    | `/get-key`         | Retrieve AES encryption key             |
| [POST](#post-licence)   | `/licence`         | License validation or creation          |

## `GET /ping`
---

Returns a JSON response confirming the server is alive.

### **Response**
-
```json
{
  "message": "pong"
}
```


## `POST /handshake`
---
Initiates a secure handshake between the client and server.


### **Description**

The `/handshake` endpoint accepts a JSON payload containing the client's RSA public key, generates a new session on the server side with its own RSA key pair, and responds with the server's public key and a unique session ID. This session is valid for a short period.

This mechanism establishes a secure communication channel using asymmetric cryptography.


### **Request**

- **Method:** POST  
- **Content-Type:** application/json  
- **Body schema:**

    ```json
    {
        "publicKey": "string"
    }
    ```

| Field | Description                                                    |
|--------|---------------------------------------------------------------|
| publicKey    | The client's RSA public key in PEM format.              |


### **Response**
-    - **Status Code:** 200 OK

     - **Content-Type:** application/json

     - **Body:**

         ```json
         {
             "publicKey": "string",
             "Session-ID": "string"
         }
         ```
-   
    - **Status Code:** 429 Too Many Requests

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "error": "Too Many Requests" 
        }
        ```

| Field | Description                                                    |
|--------|---------------------------------------------------------------|
| publicKey    | The server's RSA public key in PEM format               |
| Session-ID    | A unique session identifier (URL-safe Base64 random string without padding)    |


## `POST /digital-signature`
---
Verify client's digital signature and return a server-signed message.


### **Description**

The `/digital-signature` endpoint is used to verify the client's digital signature using their public key exchanged during the handshake. If the signature is valid, the server will return its own digitally signed payload as proof of identity.
This mechanism ensures mutual verification of possession of private keys between the client and server.

This mechanism establishes a secure communication channel using asymmetric cryptography.


### **Request**

- **Method:** POST  
- **Content-Type:** application/json  
- **Header**:
    ```json
    "Session-ID": "string"
    ```
- **Body schema:**

    ```json
    {
        "Payload": "string",
        "Signature": "string"
    }
    ```

| Field | Description                                                          |
|---------------|--------------------------------------------------------------|
| Session-ID    | Session identifier received from `/handshake`.               |
| Payload       |  Original signed message                                     |
| Signature     | Base64-encoded RSA-PSS signature                             |

### **Response**

- 
    - **Status Code:** 200 OK

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "Payload": "string",
            "Signature": "string"
        }
        ```
    | Field | Description                                                    |
    |---------------|--------------------------------------------------------|
    | Payload       |  Original signed message                               |
    | Signature     | Base64-encoded RSA-PSS signature                       |

-   
    - **Status Code:** 400 Bad Request

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "error": "invalid JSON" 
        }
        ```
        ```json
        {
            "error": "invalid signature"
        }
        ```
        ```json
        {
            "error": "client public key is missing" 
        }
        ```
-   
    - **Status Code:** 401 Unauthorized

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "error": "invalid or expired session" 
        }
        ```
-   
    - **Status Code:** 429 Too Many Requests

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "error": "Too Many Requests" 
        }
        ```
- 
    - **Status Code:** 500 Internal Server Error

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "error": "internal server error"
        }
        ```

## `GET /get-key`
---
Retrieve **AES-256** encryption key


### **Description**

Returns an encrypted **AES-256** key for secure communication.
The key is encrypted using the client's public **RSA** key from the initial handshake.
Requires a valid and active **Session-ID** header.


### **Request**

- **Method:** GET  
- **Header**:
    ```json
    "Session-ID": "string"
    ```

| Field | Description                                                          |
|---------------|--------------------------------------------------------------|
| Session-ID    | Session identifier received from `/handshake`.               |


### **Response**

-
    - **Status Code:** 200 OK

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "key": "string" 
        }
        ```

    | Field | Description                                                    |
    |--------|---------------------------------------------------------------|
    | key    | base64 encrypted aes key                     |
-   
    - **Status Code:** 400 Bad Request

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "Error": "missing public key"
        }
        ```
-   
    - **Status Code:** 401 Unauthorized

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "Error": "invalid or expired session"
        }
        ```
-   
    - **Status Code:** 429 Too Many Requests

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "error": "Too Many Requests" 
        }
        ```
-   
    - **Status Code:** 500 Internal Server Error

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "Error": "internal server error"
        }
        ```
## `POST /licence`
---
Verify client's Hwid and generate/send existing licence.


### **Description**

Returns a licence key for the device identified by **HWID**.
**HWID** must be encrypted using **AES** (key obtained from `/get-key`).
Licence is returned encrypted via **AES**.
Requires a valid and active **Session-ID** header.


### **Request**

- **Method:** POST  
- **Content-Type:** application/json  
- **Header**:
    ```json
    "Session-ID": "string"
    ```
- **Body schema:**

    ```json
    {
        "Hwid": "string"
    }
    ```

| Field | Description                                                          |
|---------------|--------------------------------------------------------------|
| Session-ID    | Session identifier received from `/handshake`.               |
| Hwid      |  base64 AES encrypted hwid (unique hardware id of some type)     |

### **Response**

- 
    - **Status Code:** 200 OK

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "licence": "<base64-AES-encrypted-licence>"
        }
        ```
    | Field | Description                                                    |
    |---------------|--------------------------------------------------------|
    | licence       |  base64 AES encrypted licence                              |

-   
    - **Status Code:** 400 Bad Request

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "error": "invalid JSON"
        }
        ```

        ```json
        {
            "error": "invalid Hwid"
        }
        ```
-   
    - **Status Code:** 401 Unauthorized

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "error": "invalid or expired session"
        }
        ```
-   
    - **Status Code:** 429 Too Many Requests

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "error": "Too Many Requests" 
        }
        ```
- 
    - **Status Code:** 500 Internal Server Error

    - **Content-Type:** application/json

    - **Body:**

        ```json
        {
            "error": "internal server error"
        }
        ```
        
# Database Schema

## Devices Table
| Column      | Type         | Description                              |
|-------------|--------------|------------------------------------------|
| Id          | INT (PK)     | Unique device identifier                 |
| Hwid        | NVARCHAR(128)| Hardware ID, unique                      |
| Uid         | NVARCHAR(128)| Generated unique device identifier, nullable     |
| LicenceKey  | NCHAR(128)   | Base64 encoded license key, nullable     |
| DateTime    | DATETIME     | Last update timestamp, nullable          |

# SQL Server Setup

## 1️⃣ SQL Server Installation
- **Version used:** SQL Server 2019 Express (MSSQL15)  
- **Download link:** [Microsoft SQL Server Downloads](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)  
- **Authentication options:**
  - Windows Authentication (default)  
  - SQL Server Authentication (`sa` login)

---

## 2️⃣ Enable SQL Server Authentication
By default, SQL Server uses Windows Authentication. To enable the `sa` login:  

1. In **SSMS**, right-click the server → **Properties** → **Security** → select **SQL Server and Windows Authentication mode**.  
2. Right-click on `sa` → **Properties** → **Status** → **Enabled**.  
3. Set the password (`sapassword`) using T-SQL:

```sql
ALTER LOGIN sa WITH PASSWORD = 'sapassword';
```

4. Restart the server

## 3️⃣ Enable TCP/IP for Go Application

1. Open **SQL Server Configuration Manager** → **SQL Server Network Configuration → Protocols for SQLEXPRESS**.  
2. Enable **TCP/IP**.  
3. Set the port to **1433** (optional but recommended for static connection).  
4. If needed, allow port 1433 in Windows Firewall.
5. Ensure that the **SQL Server Browser** service is running and set to **Automatic** startup. This is required for clients to locate the database instance.  
6. Restart the server

---
