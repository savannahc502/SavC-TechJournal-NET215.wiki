# Cryptography Overview: 

* Cryptography: "lock and key" that protects data through encryption (like a disguise)
  - Cipher: method to encrypt text
  - Plaintext: og text
  - Ciphertext: encrypted text
  - Encrypt: the process of disguising text
  - Decryption: removing the encryption 
  - Algorithm: step-based procedure for calculations (think PEMDAS)
  - Key: a piece of information that determines the function output of a cryptographic algorithm or cipher (think Ceaser Cipher key that determines the shifting value of the alphabet) 
  - Hash Function: an algorithm that takes data and returns a **_fixed-size_** bit string
    - Message Digest: the result of a hash function

Reasons for Cryptography
- Confidentiality (private)
- Integrity (not altered)
- Authentication (user is who they claim)
- _**Non-repudiation**_: ensure the user performed the activity with proof they cannot deny

Common Application: 
- Encryption of data in transit vs. data at rest
- Symmetric Encryption (secret key)
- Asymmetric Encryption (private-public key pair) 

[[Notes on Symmetric vs. Asymmetric]](https://github.com/savannahc502/SavC-TechJournal-FirstYear/wiki/SEC-250_SP23#week-7-encryption-and-hashing)

***

# Symmetric vs. Asymmetric Encryption Schemes Visual: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/499f280d-1257-4531-a70e-d7d973c281e2)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/0a5debef-5f01-4813-a69c-753910d6202b)

***
# Digitial Certificates: 

Public keys are often shared using digital certificates that identify a user or a server. This contains information like the organization name, the organization that issued the certificate, the subject's email and country, and the subject's public key. 

***

# Transport Layer Security (TLS) 
TLS is a cryptographic protocol designed to secure network traffic done on layer 6 (though debate on the layer). HTTPS relies on this protocol to establish secure communications. 
- **_Relies on both symmetric and asymmetric encryption_**
  - Uses asymmetric encryption to exchange a symmetric key
  - Uses symmetric encryption to encrypt the rest of the communication 
- Typically uses TCP transport layer protocol 

TLS Steps: 
1. Client and Server go through the usual 3-way handshake (SYN, SYN-ACK, ACK)
  - In an https session, after the 3-way handshake, the first few packets are in plaintext as the symmetric key has not been exchanged yet 
2. Client sends a Client Hello message containing the TLS version, the session ID, and a random number to use for symmetric key encryption later
3. Server responds with a Server Hello message containing the TLS version, and a second random number for symmetric key encryption later. 
4. Server sends a digital certificate with its public key
5. Server sends a Server Hello Done message
6. The client sends a pre-master secret to the server
   - the secret is encrypted with the servers public key
   - the master key for the session is then generated using the pre-master secret and random numbers form earlier
   - this is the symmetric key for the rest of the communication 
7. Client sends a Handshake Finished message and is ready to encrypt data
8. The server will send its own Handshake Finished message
9. ready to encrypt 

TLS DOES NOT Protect: 
- IP addresses of Client and Server
- Ports of Client and Server
- The relative size of the files/sites you receive
- The DNS request your browser may have made to connect to the server 

Certificate Authorities: 
- Entities that issue digital certificates to organizations
- Act as a trusted third-party
- Many of the CAs are baked into the browser
- You can generate them yourselves, but browsers won't trust them by default