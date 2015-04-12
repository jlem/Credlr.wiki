# In One Sentence:

Credlr is a service which allows a person to request confidential information (such as server passwords or SSH keys) from another person, which the requestee can then send securely rather than through other unsecured channels, like email.

# Scenarios

## Scenario 1:

Jim needs access to the administration section of a client's website to make some modifications to their settings & configuration, but Jim doesn't have the username or password. Jim requests a username and password from his client, who then sends them via email. Should Jim's or his client's email ever be compromised, those credentials are now exposed. Jim's client needs a secure and *non-peristent* way of transferring the username and password.


## Scenario 2:

Jim also realizes he needs SSH access to a server, which does not allow password authorization. Jim generates a new RSA key on his machine, and needs a secure way of sending his public key to his client so that he can SSH into the server.


## Scenario 3:

Security Manager Bob needs his employees to be able to share credentials the way Jim and his client needed to be able to, but he's really paranoid. Bob wants a service that:

1. Uses asymmetric public/private encryption keys for encrypting and decrypting messages because a symmetric shared key to unlock credentials must also be transferred between both parties, making it vulnerable to interception.

2. Has no possible way of knowing the requester's private key, and thus has no possible way of decrypting anything sent to that user.

3. Never uses the same key pair twice.

4. Never stores data (or the one-time public keys used for encrypting) any longer than is absolutely necessary.

5. Provides a way for the requester to verify what they're getting hasn't been tampered with along the way (e.g. verify a bogus public SSH key hasn't been sent, potentially allowing a MITM attacker to get the requester to unwittingly install a malicious key on his server).

6. Is still relatively easy to use so that users don't have to bend over backwards just to share a simple password or public SSH key. However, the service should favor security over convenience.


# Unknowns / Concerns 

Must provide a way for a requestee to verify the requester's identity. Should a malicious user gain access to someone's account, they could send requests on behalf of that user, potentially tricking the requestee into giving up sensitive credentials.

**Possible Solution**

To prevent unsolicited requests from compromised accounts, it should be necessary for the user who will ultimately send the sensitive credentials to be the one who initiates the transaction in the first place, and ideally through a secondary channel that the attacker must also have compromised.

Potential flow:

1. Sender will initialize the process by creating a Transfer, which is a unique URL (Transfer Token) sent to the requester's email. Users cannot change / edit their emails, so there is no way for an attacker to change the destination email for Transfers.

2. Requester clicks link via email, which takes them to their browser, where the private / public key will be automatically generated, and a Transfer Envelope is sent to the sender. The Transfer Envelope is the combination of unique URL, and requester's public key (served from the server, to the browser for encryption). Requester's private key is then saved in local storage.

3. Sender puts their sensitive data in the Transfer Envelope where it gets encrypted via the browser, and sends it back via email to the requester as another unique URL that references the original Transfer token. The public key is destroyed.

4. Requester opens link, which then uses the original Transfer token to look up the private key from local storage, and decrypts the message. Upon successful decryption, the private key is destroyed, and all traces of the Transfer are removed from the server.


# Terminology
[See: Terminology](Terminology)

