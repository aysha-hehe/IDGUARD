# IDGuard – Secure Identity Verification Using QR and RSA Cryptography

## About
IDGuard is a prototype that demonstrates identity information verification using QR codes and RSA digital signatures.

## Features
- RSA-2048 key pair generation
- Digital signatures using RSA-PSS and SHA-256
- QR code generation
- Signature verification
- Detection of modified identity information

## Technologies Used
- HTML
- CSS
- JavaScript
- Web Crypto API
- QRCode.js

## Working
1. Enter sample identity details.
2. Generate an RSA digital signature.
3. Generate a QR code containing the signed data.
4. Verify the signature using the public key.
5. Modify the identity data to demonstrate tamper detection.
   
## Demo link
https://drive.google.com/file/d/1UuAM5UtLRFIdhWLSkisMkOVHQHis0J5X/view?usp=sharing

## Limitations
This is a demonstration prototype. It does not perform physical ID card verification or establish the identity of the cardholder. The RSA key pair is generated for the current browser session.


