So far, we have 2 entities:
- users
- camps
  
## Users
  
### Types 

In the application, you can create the following user _types_:
- **volunteer**
  - can be associated with several camps
- **refugee**
  - can only be associated with one camp
- **asylum seeker**
  - can only be associated with one camp
  
  
There is one other user _type_ that can be created from outside the app:
- **owner**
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

### Database structure

```php
users => {
  'user_id_1' => {
    string id,
    Enum type : {'refugee', 'asylum_seeker', 'volunteer', 'owner'},
    Map<string, string> roles : {'camp_admin' => 'camp_1_id', 'camp_admin' => 'camp_2_id', ...},
    Set<string> camps : {'camp_1_id', ...},
    << all other user data: name/surname/all of it>>
  },
  'user_id_2' => ...
  ...
}

owners => {
  'user_id_1',
  'user_id_2',
  ...
}

refugees => {
  'user_id_1',
  'user_id_2',
  ...
}

asylum_seekers => {
  'user_id_1',
  'user_id_2',
  ...
}

volunteers => {
  'user_id_1',
  'user_id_2',
  ...
}
```

## Camps

### Types

There is only one camp type, has location data and a list of users affiliated with it.

### Database structure

```php
camps => {
  'camp_id_1' => {
    string id,
    string name,
    Set<string> admins => {'user_id_1', 'user_id_2', ...},
    Map location => {
      double latitude,
      double longitude,
      // TODO string city_id,
      string city_name,
      string country_name,
      string address,
    },
    Set<string> campers => {'user_id_1', 'user_id_2', ...},
  },
  'user_id_2',
  ...
}

// TODO cities
```
