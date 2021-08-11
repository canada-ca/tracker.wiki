Tracker relies on [Notification](https://notification.canada.ca/) to send emails and text messages for various purposes.

### Templates
- [Authenticate Security Code - Email](#authenticate-security-code---email)
- [Authenticate Security Code - Text](#authenticate-security-code---text)
- [Organization Invite Create Account (EN) - Email](#organization-invite-create-account-en---email)
- [Organization Invite Create Account (FR) - Email](#organization-invite-create-account-fr---email)
- [Organization Invite Notification (EN) - Email](#organization-invite-notification-en---email)
- [Organization Invite Notification (FR) - Email](#organization-invite-notification-fr---email)
- [Two Factor Code (EN) - Text](#two-factor-code-en---text)
- [Two Factor Code (FR) - Text](#two-factor-code-fr---text)
- [User Password Reset (EN) - Email](#user-password-reset-en---email)
- [User Password Reset (FR) - Email](#user-password-reset-fr---email)
- [Verification Email (EN) - Email](#verification-email-en---email)
- [Verification Email (FR) - Email](#verification-email-fr---email)

#### Authenticate Security Code - Email
**Description**: This email is used when users have two factor authentication setup and configured to send to their email. When the user logs in Tracker will generate a security code to two factor authenticate the user and send it to their email in this message format.

**Subject**:
```
Authenticate | Système de suivi du GC – NOTIFICATION – Authentification
```
**Message**:
```
GC TRACKER NOTIFICATION

Hi ((user)),

((tfa_code)) is your authentication code to log in to Tracker.

GC Tracker
Government of Canada

---

NOTIFICATION DU SYSTÈME DE SUIVI DU GC

Bonjour ((user)),

Le ((tfa _code)) est votre code d’authentification pour ouvrir une session dans le Système de suivi. 

Système de suivi du GC 
Gouvernement du Canada
```
---
#### Authenticate Security Code - Text
**Description**: This email is used when users have two factor authentication setup and configured to send to their phone via text. When the user logs in Tracker will generate a security code to two factor authenticate the user and send it to their phone via text in this message format.

**Message**:
```
((tfa_code)) is your Tracker authentication code/((tfa_code)) est votre code d’authentification pour vous connecter à Suivi.
```
---
#### Organization Invite Create Account (EN) - Email
**Description**: This template is used to inform a potential user when they have been invited to an organization, however the email that the message is being sent to is not associated with any account in the Tracker system. This template includes a sign up link that will automatically assign the user to the organization they were invited to upon sign up completion.

**Subject**:
```
GC TRACKER – NOTIFICATION – You have been invited to ((organization_name))
```
**Message**:
```
GC TRACKER NOTIFICATION

Hi ((display_name)),

This is a notification email informing you that you have been invited to ((organization_name)) on GC Tracker.

However, we have not been able to find an account with your email. 

Please follow the [link](((create_account_link))) within 24 hours of receiving this email to create an account. You will be assigned to this organization upon account creation.

GC Tracker 
Government of Canada 
```
---
#### Organization Invite Create Account (FR) - Email
**Description**: This is the French translation of [Organization Invite Create Account (EN) - Email](#organization-invite-create-account-en---email).

**Subject**:
```
SYSTÈME DE SUIVI DU GC – NOTIFICATION – Vous avez reçu une invitation de ((organization_name))
```
**Message**:
```
NOTIFICATION DU SYSTÈME DE SUIVI DU GC

Bonjour ((display_name)),

Le présent courriel de notification a pour but de vous informer que vous avez reçu une invitation de ((organization_name)) sur le Système de suivi du GC.

Cependant, nous n’avons pas été en mesure de trouver un compte associé à votre adresse de courriel. 

Veuillez cliquer sur le [lien](((create_account_link))) dans les 24 heures suivant la réception du présent courriel pour créer votre compte. Vous ferez partie de cette organisation 

lorsque votre compte sera créé.

Système de suivi du GC 
Gouvernement du Canada
```
---
#### Organization Invite Notification (EN) - Email
**Description**: This template is used as a general notification to users when they are invited to an organization, that already have an email already associated with Tracker.

**Subject**:
```
GC TRACKER – NOTIFICATION – You have been invited to ((organization_name))
```
**Message**:
```
GC TRACKER NOTIFICATION

Hi ((display_name)),

This is a notification email informing you that you have been invited to ((organization_name)) on GC Tracker.

The next time you log in you will be able to see that organization's details.

GC Tracker
Government of Canada 
```
---
#### Organization Invite Notification (FR) - Email
**Description**: This is the French translation of [Organization Invite Notification (EN) - Email](#organization-invite-notification-en---email).

**Subject**:
```
SYSTÈME DE SUIVI DU GC – NOTIFICATION – Vous avez reçu une invitation de ((organization_name))
```
**Message**:
```
NOTIFICATION DU SYSTÈME DE SUIVI DU GC

Bonjour ((display_name)),

Le présent courriel de notification a pour but de vous informer que vous avez reçu une invitation de ((organization_name)) sur le Système de suivi du GC.

La prochaine fois que vous ouvrez une session, vous pourrez voir les détails de cette organisation.

Système de suivi du GC 
Gouvernement du Canada
```
---
#### Two Factor Code (EN) - Text
**Description**: This template is used to verify the users phone number when they add it to their account.

**Message**:
```
Please verify your account with the following code: ((verify_code)) to enable two factor authentication on your account.
```
---
#### Two Factor Code (FR) - Text
**Description**: This is the French translation of [Two Factor Code (EN) - Text](#two-factor-code-en---text)

**Message**:
```
Veuillez vérifier votre compte avec le code suivant: ((verify_code)) pour permettre une authentification à deux facteurs sur votre compte.
```
---
#### User Password Reset (EN) - Email
**Description**: This template is used when a user requests to reset their password after forgetting their password. In this template they are sent a link that will allow them to reset their password easily.

**Subject**:
```
GC TRACKER – NOTIFICATION – Tracker Password Reset
```
**Message**:
```
GC TRACKER NOTIFICATION

Hi ((user)),

To reset your GC Tracker account password please follow the provided link: [Reset Password](((password_reset_url)))

Please note the above link will be valid for the next 60 minutes.

GC Tracker
Government of Canada 
```
---
#### User Password Reset (FR) - Email
**Description**: This is the French translation of [User Password Reset (EN) - Email](#user-password-reset-en---email).

**Subject**:
```
SYSTÈME DE SUIVI DU GC – NOTIFICATION – Réinitialisation du mot de passe du Système de suivi
```
**Message**:
```
NOTIFICATION DU SYSTÈME DE SUIVI DU GC

Bonjour ((user)),

Pour réinitialiser le mot de passe de votre compte du Système de suivi du GC, veuillez cliquer sur le lien fourni : [Réinitialisation du mot de passe](((password_reset_url)))

Veuillez noter que le lien ci-dessus n’est valable que pour les prochaines 60 minutes.

Système de suivi du GC 
Gouvernement du Canada
```
---
#### Verification Email (EN) - Email
**Description**: This template provides the user with a link to verify their account. It is sent to the user when they initially they sign up, and if they do not verify right away they are able to resend the link in the `Account Settings` page.

**Subject**:
```
GC TRACKER – NOTIFICATION – Tracker Account Verification 
```
**Message**:
```
Hi ((user)),

To verify your email address please follow the provided link: [Verify Email](((verify_email_url)))

Please note the above link will be valid for the next 60 minutes. 

GC Tracker 
Government of Canada 
```
---
#### Verification Email (FR) - Email
**Description**: This is the French translation of [Verification Email (EN) - Email](#verification-email-en---email).

**Subject**:
```
SYSTÈME DE SUIVI DU GC – NOTIFICATION – Vérification de compte du Système de suivi 
```
**Message**:
```
NOTIFICATION DU SYSTÈME DE SUIVI DU GC

Bonjour ((user)),

Pour vérifier votre adresse de courriel, veuillez cliquer sur le lien fourni: [Vérification de compte](((verify_email_url)))

Veuillez noter que le lien ci-dessus n’est valable que pour les prochaines 60 minutes.

Système de suivi du GC 
Gouvernement du Canada
```