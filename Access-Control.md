**As of v0.1.1 GitHub OAuth is the only supported authorization method**  
* [User Types](https://github.com/zeagler/tangerine/wiki/Access-Control#user-types)  
* [No Auth](https://github.com/zeagler/tangerine/wiki/Access-Control#no-auth)  
* [GitHub OAuth](https://github.com/zeagler/tangerine/wiki/Access-Control#github-oauth)  
  * [How to Setup an OAuth Application](https://github.com/zeagler/tangerine/wiki/Access-Control#how-to-setup-an-oauth-application)  
  * [How to add a user](https://github.com/zeagler/tangerine/wiki/Access-Control#how-to-add-a-user)  
  * [How GitHub OAuth authentication works](https://github.com/zeagler/tangerine/wiki/Access-Control#how-github-oauth-authentication-works)  

***
### User Types
Tangerine supports two user types: `admin` and `user`.

The `admin` user type will have complete access to Tangerine and will be able to modify all options. This includes authorized users, host configurations, scaling rules, Docker registry credentials, and all other internal options. `admin` users will be able to restore a disabled task or completely purge the task from the database, including run history. `admin` users will also have all the abilities of the regular `user` type.

The `user` user type will be able to view, create, modify and disable tasks. They will not be able to restore or purge a disabled task. They will be allowed to view the active hosts in the infrastructure but not allowed to manually scale or change scaling options. They will not be able to view or access the admin panel or change options.

### No Auth
For development and demonstration purposed you can set `USE_AUTH: False` under the `Web` section in the `config.yml` file. This will allow anyone with the URL to have admin access to the web interface. As such this should never be used in a production or live environment.

### GitHub OAuth
#### How to Setup an OAuth Application
Ensure that you are logged in to the GitHub account that you will use to manage the OAuth application. Go to the account settings, under `Developer settings` click `OAuth applications`. On that page you can see and manage all of your existing applications using OAuth. There is a button in the top right hand corner that reads [Register a new application](https://github.com/settings/applications/new). Click on that button. The link will take you directly to the `New OAuth Application` page. From there you can fill out the fields.

`Application name` - Is the name that users will see when Tangerine asks them for authorization to view public information.  
`Homepage URL` - This will be visible on the same page that the user is directed to when Tangerine requests authorization.  
`Application description` - Same as above  
`Authorization callback URL` - This needs to be the login page of the Tangerine deployment. This is the location that GitHub will drop the user off at with the `code` Tangerine needs when retrieving the information about a user.

After all the fields are filled in you should have something to the effect of
```
Application name: Tangerine - Dev
Homepage URL: https://my-tangerine.deployment.com
Application description: Authenticates the identity of the development team so that they can use the Tangerine task scheduler.
Authorization callback URL: https://my-tangerine.deployment.com/login
```

After registering the application you will be provided a `client id` and `client secret` which you will need to add to the `config.yml` file under the `Web` section.  Like so:
```
Web:
  ...
  GITHUB_OAUTH_ID: xxxxxxxxxxxxxxxxxxxx
  GITHUB_OAUTH_SECRET: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
  ...
```

#### How to add a user
Until the admin panel has a section for user management you will need to use a manual `INSERT` query to add authorized users. To do this, use a postgres client such as `psql` to access the postgres database. 

Use the Github API to find the id of the user you want to authorize. In a web browser navigate to https://api.github.com/users/{username} where `{username}` is the username of the Github user. 

In the postgres client execute the following query, replace the bracketed variables with the appropriate values.
`INSERT INTO authorized_users VALUES ({github id}, {github username}, {usertype})`

Repeat this for each user that needs access to the Tangerine deployment.

#### How GitHub OAuth authentication works
1. A user clicks `Authorize with Github` from the Tangerine login page
2. The user is redirected to the Github OAuth page. The page can be accessed at https://github.com/login/oauth/authorize?client_id={client_id} where `{client_id}` is the id generated when the OAuth application was created.  
2a. If this is the first time the user tried to access Tangerine they will see a Github page that asks them if Tangerine can access their public information. Tangerine only request the public user id and username so that it can verify the user is indeed who they claim to be.
3. Github will drop the user off at the login page with an additional url parameter `code=xx` This code is a single use token that is used to retrieve a temporary access token from Github's API
4. Tangerine uses the code and pings the Github API for an access token using the request https://github.com/login/oauth/access_token?client_id={client_id}&client_secret={client_secret}&code={code}. The JSON response will contain an access token if the code was valid. Otherwise Tangerine will return `Login Failed` and will not authorize the user.
5. Tangerine uses the access token to get the user id and username. The request https://api.github.com/user?access_token={access_token} will return a JSON response that has all the public information of the user
6. The username and user id is parsed from the previous response and the table `authorized_users` is queried to determine if the Github user is authorized to use the application
7. If the user is authorized Tangerine will store the user id, username, and appropriate user level in the session and mark the session as authorized. The session will remain authorized for 30 minutes after the last interaction with the web interface, then the user will be redirected to the login page and will need to login again.

See the `security` wiki page [16] for information about how Tangerine secures sessions.