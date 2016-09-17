**In later updates configuration settings will be managed in the web interface. They will not require a `config.yml` file but the options will be setup in a similar structure.**

***

The configuration file used by Tangerine - `config.yml` - is a YAML document that is split into 6 parts. The [config.yml.example](https://github.com/zeagler/tangerine/blob/master/config.yml.example) file provided in the repository can be used as a template to create the configuration file.
* [Amazon](https://github.com/zeagler/tangerine/wiki/configuration#amazon)
* [Agent](https://github.com/zeagler/tangerine/wiki/configuration#agent)
* [Docker](https://github.com/zeagler/tangerine/wiki/configuration#docker)
* [Postgresql](https://github.com/zeagler/tangerine/wiki/configuration#postgresql)
* [Slack](https://github.com/zeagler/tangerine/wiki/configuration#slack)
* [Web](https://github.com/zeagler/tangerine/wiki/configuration#web)

#### Amazon
```
Amazon:
  ENABLED: True
  EC2_SCALE_LIMIT: 20
  SPOT_FLEET_REQUEST_ID: sfr-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```
This section tells Tangerine if it should scale the infrastructure using AWS. This will allow Tangerine to create hosts that will be used to execute tasks. It will also allow Tangerine to terminate unneeded hosts when they are no longer needed. See the `Scaling in the Cloud` wiki page [17] for information about how this works and how to setup an IAM role to allow Tangerine to manage EC2 instances.

* `ENABLED` - This option tells Tangerine if scaling with Amazon is allowed
* `EC2_SCALE_LIMIT` - This is the number of hosts that Tangerine will be limited to when provisioning EC2 instances. Tangerine will not create a new host if the host count would exceed this limit.
* `SPOT_FLEET_REQUEST_ID` - will be deprecated in v0.2.1 - This is the id of the spot fleet request (sfr) that is used when scaling out hosts. As this is being replaced with internal host configurations, an example of the spot fleet configuration will not be supplied.

#### Agent
```
Agent:
  DEVELOPMENT: False
```
This section will have options that govern how a Tangerine agent should act.

* `DEVELOPMENT` - This option is only used for development and demonstration on local machines. If this is `True` the host address, instance-id, and instance-type reported by the agent will be generic values. If this is `False` the correct values will be reported.

#### Docker
```
Docker:
  log_directory: "/logs"
  registry: {
    name: quay
    username: my_pull_bot
    password: my_password
    url: https://quay.io/
  }
```
This section sets the directory for container logs and provides credentials for docker registries with private images.

* `log_directory` - This is a directory, available to the Tangerine Agent, that will be used to record all of the container logs. This directory is also used by the server when a user requests the container log of a run.  
* `registry` - This will hold information about an account used to access a Docker registry  
  * `name` - A name you will recognize when managing these credentials in Tangerine  
  * `username` - The username of the account  
  * `password` - The password of the account. As this is stored as plaintext (v0.2.1) a read-only account is recommended  
  * `url` - The URL of the registry

#### Postgresql
```
# Leave PGPASS is blank if you are using a pgpass file
Postgresql:
  PGHOST: localhost
  PGPASS: postgres
  PGPORT: 5432
  PGUSER: postgres
  PGDATABASE: postgres
```
This section has the information needed to connect to the postgres database. The password is stored as plaintext, [Track this issue for updates on encryption](https://github.com/zeagler/tangerine/issues/38). The database and hosts should exist in a private network until more security is in place.
* `PGUSER` - The user Tangerine should use when logging into the database. See [Inside the Database](https://github.com/zeagler/tangerine/wiki/Inside-the-Database) for permissions required by Tangerine.
* `PGHOST` - The address where the postgres database can be accessed
* `PGPORT` - The port listening for postgres traffic
* `PGPASS` - Set this to the account password if you are not using a `.pgpass` file
* `PGDATABASE` - The database Tangerine will use when creating and managing tables

#### Slack
```
Slack:
  ENABLED: True
  SLACK_WEBHOOK: https://hooks.slack.com/services/Txxxxxxxx/Bxxxxxxxx/xxxxxxxxxxxxxxxxxxxxxxxx
```
This section tells Tangerine if it should send slack messages and where to send them. See the `Slack` wiki page [18] for information about what is communicated and how to set up a webhook.

* `ENABLED` - `True` enables or `False` disables Tangerine's Slack notifications 
* `SLACK_WEBHOOK` - The url listening for messages

#### Web
```
Web:
  USE_AUTH: False
  GITHUB_OAUTH_ID: xxxxxxxxxxxxxxxxxxxx
  GITHUB_OAUTH_SECRET: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
  SSL_CERTIFICATE: cert.pem
  SSL_PRIVATE_KEY: privkey.pem
  SSL_CERTIFICATE_CHAIN: 
```
This section contains settings used be the web interface.

* `USE_AUTH` - `True` uses Github OAuth, `False` disables access control for development and demonstration purposes. Any user with the URL will have admin access if this is disabled.
* `GITHUB_OAUTH_ID` - The OAuth application's client id, see [Access Control](https://github.com/zeagler/tangerine/wiki/Access-Control) for information about setting up an OAuth application
* `GITHUB_OAUTH_SECRET` - The OAuth application's client secret
* `SSL_CERTIFICATE` - The location of the ssl certificate, relative to Tangerine's working directory.
* `SSL_PRIVATE_KEY` - The location of the ssl private key, relative to Tangerine's working directory.
* `SSL_CERTIFICATE_CHAIN` - The location of the ssl certificate chain, if required.