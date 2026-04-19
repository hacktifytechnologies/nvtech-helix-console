# Assessment — NVTech Helix Development Console

---

## Question 1 — MCQ

**What file on the web server exposes developer credentials and reveals the JWT key-loading mechanism?**

- A) `/config/secrets.json`
- B) `/app/settings.py`
- C) `/etc/environment`
- D) **`/.env`** ✅

> **Answer:** D — The `.env` file is directly accessible at `/.env`. It exposes the `DEV_ACCOUNT_USER` and `DEV_ACCOUNT_PASS` credentials and contains a comment revealing that JWT signing keys are loaded dynamically from `/usr/src/app/keys/` using the token's `kid` header parameter.

---

## Question 2 — MCQ

**Which JWT header parameter is manipulated to trigger the fallback secret vulnerability?**

- A) `alg` — the algorithm field
- B) `typ` — the token type
- C) **`kid` — the key identifier, which the server uses to load the signing key from disk** ✅
- D) `iss` — the token issuer

> **Answer:** C — The server constructs a filesystem path from the `kid` value and reads that file as the HMAC signing secret. Because `kid` is user-controlled and not validated, an attacker can specify a non-existent filename to trigger the `catch` block and force use of the known fallback secret.

---

## Question 3 — MCQ

**What `role` value must be set in the forged JWT payload to access the admin key management panel?**

- A) `superadmin`
- B) `developer`
- C) `root`
- D) **`admin`** ✅

> **Answer:** D — The role-based access control grants access to `/admin/keys` when the JWT payload contains `"role": "admin"`. Using the fallback secret, an attacker signs a token with this role and bypasses the privilege check.

---

## Question 4 — Fill in the Blank

**What is the fallback JWT signing secret used by the server when the key file specified in `kid` cannot be read from disk?**

**Answer:** `fallback_secret_to_prevent_crash_if_file_not_found`

> This secret is hardcoded in the server's `catch` block as a crash-prevention fallback. Because it is a known constant, any attacker who forces a file-read failure (by specifying a non-existent `kid` filename) can use it to sign arbitrary JWT tokens.

---

## Question 5 — Fill in the Blank

**What `kid` value should be set in the JWT header to force the server to use the fallback secret?**

**Answer:** `nonexistent.txt`

> Setting `kid` to any filename that does not exist in `/usr/src/app/keys/` causes the `fs.readFileSync()` call to throw an error. The server's `catch` block then assigns the known fallback secret, which can be used to sign a forged admin JWT.

---

*Lab target:* `http://localhost:80`
