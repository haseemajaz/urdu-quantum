# Lesson 5: Post-quantum cryptography

## Simple baat
Shor algorithm bari numbers factor kar sakta hai, is liye RSA aur elliptic
curve cryptography quantum computer ke samne kamzor hai. Post-quantum
cryptography aisi nayi math hai jo classical aur quantum dono hamlo se
mehfooz rehne ke liye design hai.

## Yaad rakhain
- ML-KEM, FIPS 203: key exchange ke liye.
- ML-DSA, FIPS 204: signatures ke liye.
- Harvest now, decrypt later: aaj copy kiya gaya encrypted data kal khul sakta hai.
- NIST timeline: RSA aur elliptic curves 2030 ke baad deprecated, 2035 ke baad disallowed.

## Practice
1. Apni website ka TLS check karain, key exchange kya hai?
2. Kaun sa data 10 saal tak secret rehna chahiye, list banain.
