# 08 - Password Security and Authentication

## Objective
Understand password hashing, storage, policy, and how to audit password strength on systems you own.

## How Passwords Should Be Stored
Never store plaintext. Use a slow, salted hash: bcrypt, scrypt, or Argon2 (Argon2id preferred).

### Python example — hashing and verifying with bcrypt
```python
# password_hash_demo.py
# pip install bcrypt
import bcrypt

def hash_password(plain: str) -> bytes:
    salt = bcrypt.gensalt(rounds=12)
    return bcrypt.hashpw(plain.encode(), salt)

def verify_password(plain: str, hashed: bytes) -> bool:
    return bcrypt.checkpw(plain.encode(), hashed)

if __name__ == "__main__":
    pw = "correct-horse-battery-staple"
    hashed = hash_password(pw)
    print("Stored hash:", hashed)
    print("Verify correct password:", verify_password(pw, hashed))
    print("Verify wrong password:", verify_password("wrong-guess", hashed))
```

## Auditing Your Own Password Hashes (authorized use only)
```bash
# john the ripper against your own exported hash file
john --wordlist=/usr/share/wordlists/rockyou.txt my_hashes.txt
john --show my_hashes.txt

# hashcat example (mode 3200 = bcrypt)
hashcat -m 3200 -a 0 my_hashes.txt /usr/share/wordlists/rockyou.txt
```
Only run these against credentials you own or are explicitly authorized to audit (e.g. your org's own password database during a sanctioned assessment).

## Multi-Factor Authentication (MFA)
- Prefer TOTP apps (e.g. Google/Microsoft Authenticator) or hardware keys (FIDO2/YubiKey) over SMS.
- Enforce MFA for all privileged/admin accounts first.

## Password Policy Checklist
- [ ] Minimum length 12+ characters (length matters more than complexity rules)
- [ ] No forced periodic rotation without reason (NIST no longer recommends this)
- [ ] Check new passwords against known-breached password lists
- [ ] MFA enabled for all accounts with elevated privilege
- [ ] Rate-limiting / account lockout on repeated failed logins
