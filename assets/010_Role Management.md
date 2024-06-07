# Authentication Strategy

## Status

Decided

## Context:

For the distinction between the roles of users we need to determine how we manage the user roles. This is a feature which is already accessible with Auth0. The question is if we want that, or use another function.

### Other Options Explored:

**Auth0 Role Management:** The roles in Auth0 can be managed via the management API of Auth0. The role data does not come with a user DTO, it is an own REST endpoint. In Auth0 a user can have more than one role.

**Own Role in Database:** An alternative would be to save the role in the local DB. There we could define that the user only belongs to a single role.

### Decision :

After evaluating the two options, we have decided to use an own role field in the local database. Getting the roles for all users from Auth0 would result in making many requests (requesting the role for every single user). With such a high API usage, we would outreach the free tier quota. Additionaly, in our own DB we can define by ourselves how many roles a user can have and it is easier to test the different role assignments in a local user database.
