# In One Sentence:

Credlr is a service which allows a person to request confidential information (such as server passwords or SSH keys) from another person, which the requestee can then send securely rather than through other unsecured channels, like email.

# Scenarios

## Scenario 1:

Jim needs access to the administration section of a client's website to make some modifications to their settings & configuration, but Jim doesn't have the username or password. Jim requests a username and password from his client, who then sends them via email. Should Jim's or his client's email ever be compromised, those credentials are now exposed. Jim's client needs a secure and *non-peristent* way of transferring the username and password.

[See: Scenario 1 User Flow](User-Flows)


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


# Terminology
[See: Terminology](Terminology)


# Use Cases

* **[Accounts](#accounts)**
    * [Users should be able to register new accounts](#1-users-should-be-able-to-register-new-accounts)
    * [Users should be able to log in with their account](#2-users-should-be-able-to-log-in-with-their-account)
    * [Users should be able to request a password reset](#3-users-should-be-able-to-request-a-password-reset)
    * [Users should be able to reset their password](#4-users-should-be-able-to-reset-their-password)
    * [Users should be able to change their password](#5-users-should-be-able-to-change-their-password)

* **[Contacts](#contacts)**
    * [Users should be able to add new contacts to their contact list](#1-users-should-be-able-to-add-new-contacts-to-their-contact-list)
    * [Users should be able to see and search for all of their contacts in one list](#2-users-should-be-able-to-see-and-search-for-all-of-their-contacts-in-one-list)
    * [Users should be able to remove contacts](#3-users-should-be-able-to-remove-contacts)
    * [Users should be able to undo a contact removal](#4-users-should-be-able-to-undo-a-contact-removal)

## Accounts

### 1. Users should be able to register new accounts

Form to specify 

* Name (required)
* Email (required, valid email, unique)
* Password (required, min length 8)

##### Upon successful form completion
* Send email to email address for confirmation
* Display thank you message and prompt user to check email
* Use Gravatar

##### Upon unsuccessful form completion
* Reload form with any valid entries intact
* Show errors as placeholder text, highlight invalid fields

##### Email activation
* Show confirmation page that account is active
* Account cannot be used until it is activated

### 2. Users should be able to log in with their account

Log in using email and password

Form to specify 

* Email (required)
* Password (required)
* Forgot password link

##### Upon successful form completion
* Redirect user to where ever they attempted to go before being authenticated

##### Upon unsuccessful form completion
* Reload page with generic "username/email combination invalid" error
* After 3 unsuccessful attempts, display a CAPTCHA.
* After 10 unsuccessful attempts, lock account for 1 hour and dispatch email to user

### 3. Users should be able to request a password reset

Form to specify 

* Email (required, valid email, exists)

##### Upon successful form completion
* Show confirmation message informing the user to expect an email with a link to reset their password
* Email should contain the IP address that initiated the request. Message should contain wording telling a user what to do if they didn't request the password reset.

##### Upon unsuccessful form completion
* Reload page with errors


### 4. Users should be able to reset their password

User to open link in email to show a form that specifies:

* Email (required, valid email, exists)
* New Password (required, min length 10)
* Confirm Password (required, min length 10, matches password)

##### Upon successful form completion
* Automatically log the user in and show message saying their password has been updated.
* Note: this process should trigger the save password prompt in the browser. If it turns out it doesn't, then redirect user to log in to make them log in manually.

##### Upon unsuccessful form completion
* Reload page with errors


### 5. Users should be able to change their password

Form that specifies:

* Current Password (required, valid)
* New Password (required, min length 10)
* Confirm Password (required, min length 10, matches password)

##### Upon successful form completion
* Show confirmation window indicated the password has been changed

##### Upon unsuccessful form completion
* Reload page with errors


## Contacts

### 1. Users should be able to add new contacts to their contact list

Form that specifies:

* Email (required, valid email, exists)

##### Upon successful form completion
* If user exists on Credler, send confirmation email saying someone would like to add you as contact
* If user does not exist, send confirmation email inviting user to sign up for Credler and auto-accept invitation if they do

##### Upon unsuccessful form completion
* Reload page with errors

##### Upon email confirmation
* Both users are added as mutual contacts
* User who clicked on email link is taken to confirmation window showing their newly added contact and a button to "Begin Transfer" and "remove"
* User who initially sent contact invitation is sent an email saying that the other person accepted.

### 2. Users should be able to see and search for all of their contacts in one list

* Show list of contacts by Gravatar and Name
* Show remove button next to name
* Show "Begin Transfer" button next to name
* Name is also link to Begin Transfer.

Optional form that specifies:

* Search

##### Upon searching
* Filter list of users as you type


### 3. Users should be able to remove contacts

Clicking "remove button" should break the connection on both sides (neither user sees the other anymore)

* After clicking "remove", show "undo?" button in its place.
* Show a confirmation popdown that says "Connection removed. Undo?" with a link to undo the action


### 4. Users should be able to undo a contact removal

Clicking "undo?" button should re-establish the connection

* After clicking "undo?", show "remove" button again.
* Show a confirmation popdown that says "Ok, you're still connected"