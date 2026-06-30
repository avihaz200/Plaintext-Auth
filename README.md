## Python Flask Plaintext-Auth

A basic Plaintext-Auth web app demonstrating CWE-312 (cleartext storage of sensitive information).

### Setup (WSL)

```bash
sudo apt update && sudo apt install -y python3-venv python3-pip
cd /Context-Aware-SAST/Examples/CWE-312/Python/Plaintext-Auth
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Run

```bash
python app.py
```

Open your browser to: `http://localhost:8082/`

- Register a user, then log in with the same credentials to see the welcome page.

### cURL examples

- Register:
```bash
curl -v -H "Content-Type: application/x-www-form-urlencoded" \
     --data "username=alice&password=P%40ssw0rd%21" \
     http://localhost:8082/auth/register
```

- Login:
```bash
curl -v -H "Content-Type: application/x-www-form-urlencoded" \
     --data "username=alice&password=P%40ssw0rd%21" \
     http://localhost:8082/auth/login
```

### Observe cleartext storage

Passwords are stored in plaintext in SQLite. Inspect the DB directly:

```bash
sudo apt install -y sqlite3
sqlite3 app.db "SELECT username, password FROM users;"
```

You will see the raw password values.

### Remediation (do this in real apps)

- Hash passwords with a strong algorithm (Argon2, bcrypt, or scrypt) with per‑user salt.
- Migrate existing plaintext passwords via a reset or rehash flow.
- Apply least privilege and secure/limit database backups and exports.
- Avoid logging secrets; scrub dumps and backups.
