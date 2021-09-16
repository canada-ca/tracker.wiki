# Tracker API Docs
### Quick Links
- [Tracker Permission Levels](#tracker-permission-levels)

## Tracker Permission Levels

 - Tracker has three different permissions a user can have, they are `User`, `Admin`, and `Super Admin`.
 - These permissions are stored in the users affiliation to the given organization.
 - This allows users to have different permissions levels for different organizations depending on the users needs.

### User

 The `User` permission level is the lowest level that a registered user can have.
 The `User` permission grants the following functionality:
 - Ability to view a given organization
 - View the given organizations domains and related scans
 - Add/Update domains to the organization
 - Request scans on domains

### Admin

 The `Admin` permission level is the middle level that a registered user can have, it may also be referred as `Org Admin`
 The `Admin` permission grants the following functionality:
 - All user level abilities to view given organization
 - View the given organization affiliated users
 - Remove domains from the organization
 - Invite/Update/Remove users from the organization at user or admin level

### Super Admin

The `Super Admin` permission level is the highest level of permissions a registered user can have.
This permission level gives the user the ability to do anything in Tracker other then user account related functionality. 

## Complete Permissions Breakdown by Query, Mutation, and Subscription
### Queries
- [`findDomainByDomain`](https://github.com/canada-ca/tracker/blob/master/api-js/src/domain/queries/find-domain-by-domain.js) | `User` `Admin` `Super Admin`
- [`findMe`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/queries/find-me.js) | `User` `Admin` `Super Admin`
- [`findMyDmarcSummaries`](https://github.com/canada-ca/tracker/blob/master/api-js/src/dmarc-summaries/queries/find-my-dmarc-summaries.js) | `User` `Admin` `Super Admin`
- [`findMyDomains`](https://github.com/canada-ca/tracker/blob/master/api-js/src/domain/queries/find-my-domains.js) | `User` `Admin` `Super Admin`
- [`findMyOrganizations`](https://github.com/canada-ca/tracker/blob/master/api-js/src/organization/queries/find-my-organizations.js) | `User` `Admin` `Super Admin`
- [`findOrganizationBySlug`](https://github.com/canada-ca/tracker/blob/master/api-js/src/organization/queries/find-organization-by-slug.js) | `User` `Admin` `Super Admin`
- [`findUserByUserName`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/queries/find-user-by-username.js) | `Admin` `Super Admin`
- [`isUserAdmin`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/queries/is-user-admin.js) | `User` `Admin` `Super Admin`
- [`isUserSuperAdmin`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/queries/is-user-super-admin.js) | `User` `Admin` `Super Admin`
- [`mailSummary`](https://github.com/canada-ca/tracker/blob/master/api-js/src/summaries/queries/mail-summary.js) | `User` `Admin` `Super Admin`
- [`webSummary`](https://github.com/canada-ca/tracker/blob/master/api-js/src/summaries/queries/web-summary.js) | `User` `Admin` `Super Admin`



### Mutations
- [`authenticate`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/authenticate.js) | `User` `Admin` `Super Admin`
- [`closeAccount`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/close-account.js) | `User` `Admin` `Super Admin`
- [`createDomain`](https://github.com/canada-ca/tracker/blob/master/api-js/src/domain/mutations/create-domain.js) | `User` `Admin` `Super Admin`
- [`createOrganization`](https://github.com/canada-ca/tracker/blob/master/api-js/src/organization/mutations/create-organization.js) | `User` `Admin` `Super Admin`
- [`inviteUserToOrg`](https://github.com/canada-ca/tracker/blob/master/api-js/src/affiliation/mutations/invite-user-to-org.js) | `Admin` `Super Admin`
- [`leaveOrganization`](https://github.com/canada-ca/tracker/blob/master/api-js/src/affiliation/mutations/leave-organization.js) | `User` `Admin` `Super Admin`
- [`refreshTokens`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/refresh-tokens.js) | `User` `Admin` `Super Admin`
- [`removeDomain`](https://github.com/canada-ca/tracker/blob/master/api-js/src/domain/mutations/remove-domain.js) | `Admin` `Super Admin`
- [`removeOrganization`](https://github.com/canada-ca/tracker/blob/master/api-js/src/organization/mutations/remove-organization.js) | `Admin` `Super Admin`
- [`removePhoneNumber`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/remove-phone-number.js) | `User` `Admin` `Super Admin`
- [`removeUserFromOrg`](https://github.com/canada-ca/tracker/blob/master/api-js/src/affiliation/mutations/remove-user-from-org.js) | `Admin` `Super Admin`
- [`requestScan`](https://github.com/canada-ca/tracker/blob/master/api-js/src/domain/mutations/request-scan.js) | `User` `Admin` `Super Admin`
- [`resetPassword`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/reset-password.js) | `User` `Admin` `Super Admin`
- [`sendEmailVerification`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/send-email-verification.js) | `User` `Admin` `Super Admin`
- [`sendPasswordResetLink`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/send-password-reset.js) | `User` `Admin` `Super Admin`
- [`setPhoneNumber`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/set-phone-number.js) | `User` `Admin` `Super Admin`
- [`signIn`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/sign-in.js) | `User` `Admin` `Super Admin`
- [`signOut`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/sign-out.js) | `User` `Admin` `Super Admin`
- [`signUp`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/sign-up.js) | `User` `Admin` `Super Admin`
- [`transferOrgOwnership`](https://github.com/canada-ca/tracker/blob/master/api-js/src/affiliation/mutations/transfer-org-ownership.js) | `Admin` `Super Admin`
- [`updateDomain`](https://github.com/canada-ca/tracker/blob/master/api-js/src/domain/mutations/update-domain.js) | `User` `Admin` `Super Admin`
- [`updateOrganization`](https://github.com/canada-ca/tracker/blob/master/api-js/src/organization/mutations/update-organization.js) | `Admin` `Super Admin`
- [`updateUserPassword`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/update-user-password.js) | `User` `Admin` `Super Admin`
- [`updateUserProfile`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/update-user-profile.js) | `User` `Admin` `Super Admin`
- [`updateUserRole`](https://github.com/canada-ca/tracker/blob/master/api-js/src/affiliation/mutations/update-user-role.js) | `Admin` `Super Admin`
- [`verifyAccount`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/verify-account.js) | `User` `Admin` `Super Admin`
- [`verifyOrganization`](https://github.com/canada-ca/tracker/blob/master/api-js/src/organization/mutations/verify-organization.js) | `Super Admin`
- [`verifyPhoneNumber`](https://github.com/canada-ca/tracker/blob/master/api-js/src/user/mutations/verify-phone-number.js) | `User` `Admin` `Super Admin`

### Subscriptions
- [`dkimScanData`](https://github.com/canada-ca/tracker/blob/master/api-js/src/email-scan/subscriptions/dkim-scan-data.js) | `User` `Admin` `Super Admin`
- [`dmarcScanData`](https://github.com/canada-ca/tracker/blob/master/api-js/src/email-scan/subscriptions/dmarc-scan-data.js) | `User` `Admin` `Super Admin`
- [`httpsScanData`](https://github.com/canada-ca/tracker/blob/master/api-js/src/web-scan/subscriptions/https-scan-data.js) | `User` `Admin` `Super Admin`
- [`spfScanData`](https://github.com/canada-ca/tracker/blob/master/api-js/src/email-scan/subscriptions/spf-scan-data.js) | `User` `Admin` `Super Admin`
- [`sslScanData`](https://github.com/canada-ca/tracker/blob/master/api-js/src/web-scan/subscriptions/ssl-scan-data.js) | `User` `Admin` `Super Admin`