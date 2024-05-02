# Authentication Strategy

## Status

Decided

## Context:

For the differentiation between the roles of users we need to determine how we manage the user roles. This is a feature which is already possible accessible with Auth0. The question is if we want that, or use another function.

### Other Options Explored:

**Auth0 Role Management:** The roles in Auth0 can be managed via the management api of Auth0. The role data does not come with a user get, it is an own REST endpoint. In Auth0 a user can have more than one role.

**Own Role in Database:** An alternative would be to save the role in the local DB because. There we could define that the user is able to only define a single role.

### Decision :

After evaluating the two options, we have decided to use an own role field in the database, because to get the role for all users in Auth0 we need to make a request to for every user to get the assigned roles. And with such a high api usage, we would outreach the free tier quota. In advance, in our own DB we can define by ourself how many roles a user can have and it is easier to test the different role assignments in a local user DB.
