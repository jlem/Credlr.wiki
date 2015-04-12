# Scenario 1: sending confidential text

### Terms:
- Sender: the person who will be sending the confidential text
- Requester: the person who will be requesting the confidential text

### Step 1: Sender initiates transfer so they know to expect a request
- Sender logs into Credlr
- Chooses the contact to initiate a transfer with
- Presses "Begin Transfer" button
- Unique Transfer Token (url) is created
- Email is sent to the Requester with link

### Step 2: Requester sends the Transfer Envelope back to the Sender
- Requester opens link in their email (and logs into Credlr if not already logged in)
- **Optional**: Requester can define a passphrase to prevent access to cipher text in step 4
- Requester then sends a Transfer Envelope back to Sender containing a message describing what they need
- Behind the scenes, a one-time public / private key pair is generated
- Public key is stored on the server and will be sent to the Sender's browser when they open the Transfer Envelope
- Private key is stored on Requester's local computer via local storage
- Email is sent to Sender with a link to the Transfer Envelope

### Step 3: Sender enters the confidential text and sends it back to the Requester
- Sender opens the link in their email (and logs into Credlr if not already logged in)
- Public key is destroyed on the server after being provided to the Sender's browser.
- Sender types the confidential text into a text field, and presses Send
- The browser will use the public key to encrypt the confidential text and then throw the key away
- The cipher text is stored on the server associated with the Transfer Token
- Email is sent back to the Requester with a link to open the sealed Transfer Envelope

### Step 4: Requester decrypts the information
- Requester opens the link in their email (and logs into Credler if not already logged in)
- ** Optional from step 2**: Requester enters the passphrase they defined in step 2 to unlock Cipher text
- Cipher text is destroyed on the server after being provided to the Requester's browser
- Transfer token and all traces of the transfer are destroyed on the server
- Private key is automatically retrieved from local storage based on the Transfer Token (url)
- Cipher text is decrypted and private key is thrown away after it has been decrypted
- Decrypted plain text now exists only in the Requester's browser window. If they close this window before copying the information, a new Transfer will need to be initiated.