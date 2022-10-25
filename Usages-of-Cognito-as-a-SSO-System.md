Usage of Cognito as a Single Sign-On (SSO) System
=======================


## Summary

* [Amazon Cognito](https://aws.amazon.com/cognito/) provides user management and authentication.

* Single Sign-On (SSO) means a user can login into multiple sites using the credentials of a central authentication source.




## Amazon Cognito User Pools

* Amazon Cognito is a federated user management service.
* Cognito User pools is a directory where you can store users, offer sign-up and sign-in, provide user management like changing password, update profiles, et al. This is usually the service you use when you have the requirement:  _"I want to authenticate users into my web and mobile application"._

* In user pools, you start with an un-authenticated user and you go through sign-up or sign-in and you end up with stateless JWT tokens returned to your application after successful sign-in.



### User Pool Required Attributes

| Attribute   | Description                                                  | Example           |
| ----------- | ------------------------------------------------------------ | ----------------- |
| name        | Display Name                                                 | Devon Hubner      |
| given_name  | First name                                                   | Devon             |
| family_name | Last name                                                    | Hubner            |
| nickname    | Casual name of the End-User that may or may not be the same as the `given_name`. For instance, a `nickname` value of `Mike` might be returned alongside a `given_name` value of `Michael`. | Devon             |
| email       | eMail Address                                                | `devon@hubner.org` |

### User Pool Standard Atttributes

* These are implemented following the [OpenID Connect specification](http://openid.net/specs/openid-connect-core-1_0.html#StandardClaims).
  * `address`
  * `birthdate`
  * `email`
  * `family_name`
  * `gender`
  * `given_name`
  * `locale`
  * `middle_name`
  * `name`
  * `nickname`
  * `phone_number`
  * `picture`
  * `preferred_username`
  * `profile`
  * `updated_at`
  * `website`
  * `zoneinfo`




### Sign in

* Allow sign in with verified `email` address
* Allow sign in with `preferred_username` _(a username that your users can change)_


### Cognito (JWT) Identity Token

* Is a JWT Token.
* Passed back from Cognito after successful login.

* Contains OpenID attributes about the user identity:
  * `name`
  * `given_name`
  * `family_name`
  * `nickname`
  * `email`



### Cognito API References

* https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-reference.html



### Using the Access Token

* The Access Token is a JWT Token.
* The Access Token is returned after successful login and used for making subsequent API calls.

* https://docs.amazonaws.cn/en_us/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html







## `auth.starwarsccg.org`

* Amazon Cognito operates from the custom URL `auth.starwarsccg.org`.
* `auth.starwarsccg.org` is the **Identity Provider** for all of SWCCG, effectively the source of truth.
* When visiting a **Service Provider** that requires identity, the user will be sent to `auth.starwarsccg.org` to authenticate. After authenticating, the client uses `AuthZ` tokens to access the target service.

![](sso/gemp_cognito.png)





## How services will integrate with Cognito

| Site  | Service   | Integration                                                  |
| ----- | --------- | ------------------------------------------------------------ |
| forum | phpBB     | [aws-cognito extension](https://github.com/pmill/aws-cognito) |
| www   | Wordpress | [Login with Cognito plugin](https://wordpress.org/plugins/login-with-cognito/) |
| store | Wordpress | [Login with Cognito plugin](https://wordpress.org/plugins/login-with-cognito/) |
| gemp  | GEMP      | [Login use the Cognito REST API, accessed using the AWS-SDK for Java](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-cognito.html) |
| | Javascript based services | Use AmplifyJS |


### AmplifyJS

* There is an Amplify framework _(code only)_ and there is the Amplify AWS console.
* The Amplify AWS console is a high level abstraction of many underlying AWS services. _You do not need to use the Amplify AWS console as it abstracts a lot out and makes it difficult for advanced users to modify._
* AWS highly recommends using the Amplify framework as it leverages the [Amazon Cognito Identity JS framework](https://github.com/aws-amplify/amplify-js/tree/main/packages/amazon-cognito-identity-js) _(`amazon-cognito-identity-js`)_ and makes it easier to setup authentication with Cognito for an app.
* The Amplify and Amplify UI components are extremely useful and can be tied together without all the "do it for you" backend setup.






## Migrating User Registry from Legacy RDBMS to Amazon Cognito on-demand and enabling SSO

This solution will migrate users into Amazon Cognito when they login for the first time after implementing this solution.

Inactive user accounts are left behind and can be archived off later. The solution introduces OAuth for the new authentication process and enables the customer to implement SSO across their applications which includes modern as well as legacy applications.



### Gaps and Restrictions

* GEMP limits usernames to 10 characters by setting `varchar(10)` for the `username` field in the database. **An upgrade to GEMP to allow for longer usernames will need to be made.**
* Usernames in GEMP may not match the forum. If a user chooses a final username, then the backend system will need to be updated to match.
  * If choosing GEMP username, will need to rename the Forum user.
  * If choosing Forum username, will need to rename the GEMP user.
* Forum eMail addresses may not be up to date and may not match the user during the Cognito registration process.
* Will need to rename the GEMP and Forum database username if the `preferred_username` is every changed.



## The need for a simple moderator interface

* In the event of a community standards and code of conduct violations, moderators need to be able to disable users to prevent their continued platform abuse.
* Moderators should be able to disable users without needing to access the AWS Console.

![](sso/usermod.png)
