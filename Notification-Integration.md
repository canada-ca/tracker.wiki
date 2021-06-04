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
- [User Password Reset (EN) - Email](#user-password-reset-en--email)
- [User Password Reset (FR) - Email](#user-password-reset-fr--email)
- [Verification Email (EN) - Email](#verification-email-en---email)
- [Verification Email (FR) - Email](#verification-email-fr---email)

#### Authenticate Security Code - Email
**Description**: This email is used when users have two factor authentication setup and configured to send to their email. When the user logs in Tracker will generate a security code to two factor authenticate the user and send it to their email in this message format.

**Subject**:
```
Authenticate | Authentifier
```
**Message**:
```
Hello ((user))

((tfa_code)) is your authentication code to log in to Tracker.

---

Bonjour ((user)),

((tfa_code))  est votre code d'authentification pour vous connecter à Suivi.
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
You have been invited to ((organization_name))
```
**Message**:
```
Hello ((display_name)),

This is a notification email informing you that you have been invited to ((organization_name)).

However, we have not been able to find an account with your email. 

Please follow the link below to create an account. You will be assigned to this organization upon account creation.

((create_account_link))

Thanks,

Tracker Team
```
---
#### Organization Invite Create Account (FR) - Email
**Description**: This is the French translation of [Organization Invite Create Account (EN) - Email](#organization-invite-create-account-en---email).

**Subject**:
```
Vous avez été invité à ((organization_name))
```
**Message**:
```
Bonjour ((display_name)),

Ceci est un courriel de notification vous informant que vous avez été invité au ((organization_name)).

Cependant, nous n'avons pas été en mesure de trouver un compte avec votre adresse électronique. 

Veuillez suivre le lien ci-dessous pour créer un compte. Vous serez affecté à cette organisation dès la création de votre compte.

((create_account_link))

Merci beaucoup,

Équipe Suivi
```
---
#### Organization Invite Notification (EN) - Email
**Description**: This template is used as a general notification to users when they are invited to an organization, that already have an email already associated with Tracker.

**Subject**:
```
You have been invited to ((organization_name))
```
**Message**:
```
Hello ((display_name)),

This is a notification email informing you that you have been invited to ((organization_name)).

The next time you log in you will be able to see that organization's details.

Thanks,

Tracker Team
```
---
#### Organization Invite Notification (FR) - Email
**Description**: This is the French translation of [Organization Invite Notification (EN) - Email](#organization-invite-notification-en---email).

**Subject**:
```
Vous avez été invité à ((organization_name))
```
**Message**:
```
Bonjour ((display_name)),

Ceci est un courriel de notification vous informant que vous avez été invité au ((organization_name)).

La prochaine fois que vous vous connecterez, vous pourrez voir les coordonnées de cette organisation.

Merci beaucoup,

Équipe Suivi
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
Tracker Password Reset
```
**Message**:
```
Hello ((user)),

To reset your accounts password please follow the provided link: ((password_reset_url))

Thanks,

Tracker Team
```
---
#### User Password Reset (FR) - Email
**Description**: This is the French translation of [User Password Reset (EN) - Email](#user-password-reset-en---email).

**Subject**:
```
Réinitialisation du mot de passe du compte Suivi
```
**Message**:
```
Bonjour ((user)),

Pour réinitialiser le mot de passe de votre compte, veuillez suivre le lien fourni: ((password_reset_url))

Merci beaucoup,

Équipe Suivi
```
---
#### Verification Email (EN) - Email
**Description**: This template provides the user with a link to verify their account. It is sent to the user when they initially they sign up, and if they do not verify right away they are able to resend the link in the `Account Settings` page.

**Subject**:
```
Tracker Account Verification
```
**Message**:
```
Hello ((user)),

To verify your email address please follow the provided link: ((verify_email_url))

Thanks,

Tracker Team
```
---
#### Verification Email (FR) - Email
**Description**: This is the French translation of [Verification Email (EN) - Email](#verification-email-en---email).

**Subject**:
```
Vérification du Compte Suivi
```
**Message**:
```
Bonjour ((user)),

Pour vérifier votre compte, veuillez suivre le lien fourni: ((verify_email_url))

Merci Beaucoup,

Équipe Suivi
```