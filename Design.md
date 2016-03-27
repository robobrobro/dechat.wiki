# Design
This is a preliminary, rough draft design. 

## Messaging
Utilizing asymmetric encryption, conversations between two users is completely private. The sender encrypts a message with the recipient's public key; thus, only the recipient can decrypt and read it. Also packaged with the message is the sender's RSA signature so that the recipient can verify the message's authenticity. 

### Message
- Sender's RSA signature
- Sender's public key
- RSA-encrypted message contents

## Contacts
Contact information includes, at a minimum, the person's public key, but may contain other metadata. 

The sender's public key is passed along with the message, but unencrypted, so the recipient can add the sender as a contact if desired.

### Contact
- Public key
- Metadata

## User Data
A user's information is nothing more than their private/public key pair, but it is wrapped inside a JSON file. The private key is password-protected.

## Questions
1. How do chat rooms work? 