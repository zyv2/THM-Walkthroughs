

#### **Brute-forcing Keys**

###### Way to a strong key

**length**: key size increase the time and resources needed to brute force
**Entropy**: the key should be truly random and not generated from an input
**Uniqueness**: Keys must be different across multiple platforms to prevent correlation attacks


#### **Math of RSA**

Base on the hard problem of 
```
# public key 
n = p * q
e = small public exponent usually 65537
# p and q must be prime for this to be a hard problem

# private key

phi(n) = (p-1) * (q-1)
key = inverse(e mod phi(n) )

# encryption
C = P^e mod n
s
#decryption
P = c^(key) mod n
```

#### [Ps and Qs](https://www.cl.cam.ac.uk/archive/rja14/Papers/psandqs.pdf)

**Predictable Primes**:  
If (p) or (q) are generated using a weak random number generator (e.g., seeded with system time), an attacker can recreate the key generation process and derive the primes.

**Shared Primes Across Keys**:  
When multiple RSA keys share a common prime (p), the attacker can use the greatest common divisor (GCD) method to factor n1​=p×q1​ and n2​=p×q2​, breaking both keys.

**Small Differences Between Primes**:  
If (p) and (q) are too close in value, efficient algorithms such as [Fermat's factorisation](https://en.wikipedia.org/wiki/Fermat%27s_factorization_method) method can quickly factor (n).

**Mathematical Exploits Using GCD**:  
The GCD of two public keys that share a prime can be computed in polynomial time:

GCD(n1​,n2​)=p

These vulnerabilities highlight the critical importance of randomness and diversity in prime generation for RSA security.


#### **Hashes**

A way to compress password and massages to a fixed size used for

- **Reduce size** instead of passwords we store password hashes
- **integrity checks** since hashes is one way function we can compare hashes
- **HMAC** combined with a shared key to verify integrity

##### **Weakness**

Weak hash functions like `md5` and  `sha-1 `

Lack of salting when same input produce same output attackers can use rainbow tables attack.

Weak HMAC 
- Short key
- Weak hash algo

##### **SHA-256**

Is not secure ! 

While its the best for integrity checks and file verifications.
Its bad for storing passwords
**designed to be fast and effcient**

Sha-256 is fast in brute force attacks

Better algorithms to use for password storage

**Password Hashing Schemes (PHS)**
```
bcrypt(cost= customizable)
Argon2
PBKDF2
```
These hash functions are heavy to compute and can be adaptable by the deployer to increase or decrease the cost of computations.


#### **HMAC Cracking**

```
hashcat -a 0 -m 150 digest.txt /usr/share/wordlists/rockyou.txt
```

#### **Risks of Exposing Cryptographic Keys in Client-Side Code**

- **Hardcoded API keys in Javascript**
- **Encryption Keys in Client-Side Frameworks**
- **Unsecured Configuration Files**

**Note:** check the page source for left keys, check **Network** traffic to see what data is sent by the website.
#### **Bit Flipping Attacks**

##### Causes
Unauthenticated encryption the encryption algo does not perform **integrity checks**
Mostly in Modes of operation (eg. CBC-AES)

Binascci is common in websites

When IV is prepend to the ciphertext we can control the plaintext 

Performing bit flipping by
```
# convert to ASCCI 
'0' -> 0x30
            -
'1' -> 0x31
----------
diffrence -> 0x1

# we need to xor the corresponding byte with 0x1
```