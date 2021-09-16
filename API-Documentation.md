# Tracker API Docs
### Quick Links
- [Tracker Permission Levels](#tracker-permission-levels)

## Tracker Permission Levels

 - Tracker has three different permissions a user can have, they are User, Admin, and Super Admin.
 - These permissions are stored in the users affiliation to the given organization.
 - This allows users to have different permissions levels for different organizations depending on the users needs.

### User

The User permission is the lowest level of permissions a user can have.

The following are the actions a user with the User level of permission can take:
 - [`leaveOrganization`](https://github.com/canada-ca/tracker/blob/master/api-js/src/affiliation/mutations/leave-organization.js)
 - [`findMyDmarcSummaries`](https://github.com/canada-ca/tracker/blob/master/api-js/src/dmarc-summaries/queries/find-my-dmarc-summaries.js)
 - [`createDomain`](https://github.com/canada-ca/tracker/blob/master/api-js/src/domain/mutations/create-domain.js)
 - [`requestScan`](https://github.com/canada-ca/tracker/blob/master/api-js/src/domain/mutations/request-scan.js)
 - [`updateDomain`](https://github.com/canada-ca/tracker/blob/master/api-js/src/domain/mutations/update-domain.js)
 - [`findDomainByDomain`](https://github.com/canada-ca/tracker/blob/master/api-js/src/domain/queries/find-domain-by-domain.js)
 - [`findMyDomains`](https://github.com/canada-ca/tracker/blob/master/api-js/src/domain/queries/find-my-domains.js)

### Admin
### Super Admin