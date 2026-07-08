# 09 - Cryptography Fundamentals

## Objective
Understand symmetric vs asymmetric crypto, hashing, and apply them correctly with a modern library.

## Concepts
| Concept | Example algorithms | Use |
|---|---|---|
| Symmetric encryption | AES-256-GCM | Fast, same key encrypts/decrypts |
| Asymmetric encryption | RSA, ECC | Key exchange, digital signatures |
| Hashing | SHA-256, SHA-3 | Integrity checks, fingerprints (not for passwords) |
| Password hashing | bcrypt, Argon2 | Slow, salted — for storing credentials |

## Python Example — Symmetric Encryption (AES-GCM)
```python
# aes_gcm_demo.py
# pip install cryptography
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

def encrypt(plaintext: bytes, key: bytes):
    aesgcm = AESGCM(key)
    nonce = os.urandom(12)
    ciphertext = aesgcm.encrypt(nonce, plaintext, associated_data=None)
    return nonce, ciphertext

def decrypt(nonce: bytes, ciphertext: bytes, key: bytes) -> bytes:
    aesgcm = AESGCM(key)
    return aesgcm.decrypt(nonce, ciphertext, associated_data=None)

if __name__ == "__main__":
    key = AESGCM.generate_key(bit_length=256)
    message = b"Confidential lab report"
    nonce, ct = encrypt(message, key)
    print("Ciphertext:", ct.hex())
    pt = decrypt(nonce, ct, key)
    print("Decrypted:", pt.decode())
```

## Python Example — Asymmetric Encryption (RSA)
```python
# rsa_demo.py
# pip install cryptography
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes

private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

message = b"top secret lab notes"
ciphertext = public_key.encrypt(
    message,
    padding.OAEP(mgf=padding.MGF1(algorithm=hashes.SHA256()),
                 algorithm=hashes.SHA256(), label=None)
)
plaintext = private_key.decrypt(
    ciphertext,
    padding.OAEP(mgf=padding.MGF1(algorithm=hashes.SHA256()),
                 algorithm=hashes.SHA256(), label=None)
)
print("Decrypted:", plaintext.decode())
```

## Hashing for Integrity (CLI)
```bash
sha256sum file.txt              # generate a fingerprint
sha256sum -c checksums.txt       # verify against known-good hashes
```

## Checklist
- [ ] Understand symmetric vs asymmetric use cases
- [ ] Ran the AES-GCM and RSA demo scripts
- [ ] Verified a file integrity check with sha256sum
