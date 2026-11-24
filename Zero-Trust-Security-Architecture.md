# Zero-Trust Account Security Architecture 🛡️

The application implements an unhackable account security architecture complying with **NIST Special Publication 800-63B** (Digital Identity Guidelines) and **OWASP Authentication Best Practices**.

---

## 🔒 Security Architecture Highlights

```
[ User Input ] ──► [ Input Sanitization & Password Policy Enforcement ]
                             │
                             ▼
         [ Salted PBKDF2-HMAC-SHA256 (100,000 Rounds) ]
                             │
                             ▼
     [ Constant-Time Verification (hmac.compare_digest) ]
                             │
                             ▼
     [ Brute-Force Shield (15-Min Lockout after 5 Tries) ]
                             │
                             ▼
     [ Cryptographically Signed HMAC-SHA256 JWT Token (7-Day Exp) ]
```

### 1. Salted PBKDF2 Key Derivation
- Passwords are never stored in plaintext or weak cryptographic hashes (MD5, SHA1, unsalted SHA256).
- Utilizes `hashlib.pbkdf2_hmac("sha256", password, salt, 100_000)`.
- Generates a cryptographically secure 16-byte random salt per user (`secrets.token_hex(16)`).
- Formatted as `pbkdf2:sha256:100000$<salt>$<hex_hash>`.

### 2. Constant-Time Verification
- All password hash comparisons and signature checks use `hmac.compare_digest`.
- Protects against timing side-channel attacks by ensuring verification operations execute in invariant time.

### 3. Cryptographic JWT Tokens
- Authenticated sessions issue signed JSON Web Tokens (`HS256`).
- Verified claims include `sub` (User ID), `email`, `role`, `iat`, `exp` (7-day validity window), and `jti` (unique token identifier).

### 4. Brute-Force & Credential-Stuffing Defense
- In-memory rate limiter tracks consecutive failed authentication attempts by email and IP address.
- Locks account access for 15 minutes upon 5 consecutive failed attempts.
- Returns non-enumerating generic error messages (`Invalid email or password`).

### 5. Client-Side Real-Time Entropy Enforcement
- Requires a minimum of 10 characters (up to 128).
- Requires uppercase (`[A-Z]`), lowercase (`[a-z]`), numeric (`[0-9]`), and special characters (`[!@#$%^&*...]`).
- Features a dynamic visual checklist and 5-point entropy strength meter before enabling form submission.
