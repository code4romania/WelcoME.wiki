## Entities

So far, we have 2 entities:
- users
- camps
  
  
In the application, you can create the following user _types_:
- **volunteer**
  - can be associated with several camps
- **refugee**
  - can only be associated with one camp
- **asylum seeker**
  - can only be associated with one camp
  
  
There is one other user _type_ that can be created from outside the app:
- **owner**
  - has admin rights to all the camps
  - may give admin rights to volunteers
  - can add/remove camps

Besides a _type_, a user can have additional _roles_:
- **camp admin**
  - applies only to volunteers
  - 1:1 relation with a camp; a user can be camp admin for several camps; a camp can have several admins
  - can edit details about associated camps
  - can add/remove refugees/asylum seekers from a camp
