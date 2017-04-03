## 1. Authentication

A user can be in one of the following authentication states:
1. no profile exists
2. profile exists, but not enough data 
3. profile ok

Authentication flow is divided in 2 sections: 
1. `Sign In` / `Sign Up`
2. `Profile` 

`Sign In` and `Sign Up` have different pages, but both have authentication with email, fb or google. The landing page has this section only when the user is logged out. 

`Profile` contains the user type selection (refugee / asylum seeker / volunteer), followed by profile creation (personal details, only a few are required). These components are part of the same stepper. This section is accessible during authentication when the user is in state 2 (profile exists, but not enough data).

Possible flows:
1. The user has no account (auth state 1)
   * If the user goes to `Sign Up`, picking any form of auth leads to step 2, `Profile`. This also creates a database record for the user (auth state 2)
   * Going to `Sign In` and choosing Fb also leads to `Profile` and creates a database record (auth state 2)
   * Completing `Profile` closes the flow (auth state 3)
   * Breaking `Profile` at any point keeps the incomplete database record (auth state 2)

2. The user has created an account, but is incomplete (auth state 2)
   * If the user goes to `Sign In`, picking any form of auth leads to step 2, `Profile`, with some indication that the profile is incomplete.
   * If the user goes to `Sign Up`, same story, with slightly different message 
   * Again, breaking the `Profile` step before it's completed keeps the record in (auth state 2)

3. The user has a good account (auth state 3)
   * Going to `Sign In` and picking any form authenticates the user. Doesn't go to `Profile`
   * Going to `Sign Up` and picking Fb also authenticates the user. Putting the email/pass gives a notification that a user already exists