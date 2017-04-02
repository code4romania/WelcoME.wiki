## Entities

So far, we have 2 entities:
- users
- camps
  
### Users
  
In the application, you can create the following user _types_:
- **volunteer**
  - can be associated with several camps
- **refugee**
  - can only be associated with one camp
- **asylum seeker**
  - can only be associated with one camp
  
  
There is one other user _type_ that can be created from outside the app:
- **camp owner**
  - can login in the app
  - may give admin rights to volunteers
  - can add/remove camps
  - [?] generally only has read writes and _cannot_
    - be found in camps/messenger/...
    - post in a camp/have access to messenger/...


Besides a _type_, a user can have additional _roles_:
- **camp admin**
  - applies only to volunteers
  - 1:1 relation with a camp; a user can be camp admin for several camps; a camp can have several admins
  - can edit details about associated camps
  - can add/remove refugees/asylum seekers from a camp

### Camps