* [Required Components](https://github.com/zeagler/tangerine/wiki/Installation-and-Setup#required-components)  
* [Setting up Components](https://github.com/zeagler/tangerine/wiki/Installation-and-Setup#setting-up-components)  
  * [GitHub OAuth](https://github.com/zeagler/tangerine/wiki/Installation-and-Setup#github-oauth)  
  * [Postgres](https://github.com/zeagler/tangerine/wiki/Installation-and-Setup#postgres)  
  * [Nginx](https://github.com/zeagler/tangerine/wiki/Installation-and-Setup#nginx)  
  * [AWS EFS](https://github.com/zeagler/tangerine/wiki/Installation-and-Setup#aws-efs)  
* [Example of a live deployment](https://github.com/zeagler/tangerine/wiki/Installation-and-Setup#example-of-a-live-deployment)  
  * [Local Deployment With Docker](https://github.com/zeagler/tangerine/wiki/Installation-and-Setup#with-docker)  
  * [Local Deployment Without Docker](https://github.com/zeagler/tangerine/wiki/Installation-and-Setup#without-docker)  

***

This page provides instructions to setup a Tangerine environment. As stated on the [home wiki page](https://github.com/zeagler/tangerine/wiki#neat-how-do-i-start-using-it) the environment has a specific configuration. In future versions the environment will be more malleable and easier to setup.

**Note: There will be a [setup wizard](https://github.com/zeagler/tangerine/issues/28) in the future so a config.yml file won't be necessary** 

### Required Components
* (1) EC2 host running UNIX for the server and other components
* EC2 hosts running UNIX to run the agents, this can be the same host as the server
* AWS EFS; mounted on all hosts
* A PostgreSQL database
* A Nginx reverse proxy
* Github OAuth

### Setting up Components
#### GitHub OAuth
GitHub is used to authenticate users. For development or testing purposes you can set `USE_AUTH: False` in the config.yml file. Otherwise [register a new OAuth application](https://github.com/settings/applications/new). Fill out the form with information similar to:
```
Application name: Tangerine - Dev
Homepage URL: https://my-tangerine.deployment.com
Application description: Authenticates the identity of the development team so that they can use the Tangerine task scheduler.
Authorization callback URL: https://my-tangerine.deployment.com/login
```
Edit the config.yml file to use the new `GITHUB_OAUTH_ID` and `GITHUB_OAUTH_SECRET` and ensure authorization is set to be used with `USE_AUTH: True`.

See [Access Control](https://github.com/zeagler/tangerine/wiki/Access-Control#github-oauth) for more information.

#### Postgres
This can be on RDS, a [Docker container](https://hub.docker.com/_/postgres/), ran directly on a host, or any other way that is accessible to every Tangerine server and agent. A database that can only be accessed from a private network improves security. There must be a user capable of creating, inserting, deleting or altering tables for Tangerine to use. When the server starts it will check the database to create or alter required tables. In the `config.yml` file fill out the Postgres username, password, database name, port and host.

See [Inside the Database](https://github.com/zeagler/tangerine/wiki/Inside-the-Database) for an explanation of the tables and columns being used.

#### Nginx
In this configuration Nginx is used to handle connections to the server running [CherryPy](http://www.cherrypy.org/), serve static files, and redirect HTTP connections to a secure HTTPS connection. This should be a publicly available address that has a route to the private Tangerine server. This can ran as a docker container on the same host as the Tangerine server. The stock [nginx.conf](https://github.com/zeagler/tangerine/blob/master/nginx.conf) provided in the repository can be used as-is or with a few modifications. If used as-is refer to the example below of a [live deployment](https://github.com/zeagler/tangerine/wiki/Installation-and-Setup#example-of-a-live-deployment). Otherwise edit the following lines:
```
server tangerine:443; -> server ip-address-or-host-name:443;
ssl_certificate /tangerine/cert.pem; -> certificate /path/to/cert
ssl_certificate_key /tangerine/key.pem; -> certificate /path/to/key
root /tangerine/UI; -> root /path/to/tangerine/UI/folder
```

#### AWS EFS
This can be [Amazon's EFS](https://aws.amazon.com/efs/getting-started/) or a self-hosted NFS server. While not actually a requisite for core functionality this enables a few non-crucial features like displaying logs from live container available from the interface, and makes modifying configuration files easier. This shared file system should be mounted on all of the hosts.

### Example of a live deployment
See the [Terraform](https://www.terraform.io/) configuration [11] used to setup the EFS and provision the EC2 host that the server runs on.

####What is used in this deployment?
* (1) t2.micro instance running an Ubuntu 16.04 AMI - `ami-f652979b`
* EFS
* ELB & Route53
* Docker containers for PostgreSQL, Nginx and Tangerine.
* GitHub OAuth, configured like the above section

A t2.micro instance is sufficient for all of the core components. The instance is running in a private subnet with an [AWS ELB](https://aws.amazon.com/elasticloadbalancing/) and a [Route53](https://aws.amazon.com/route53/) record to allow public access. The EFS is mounted at `/home/ubuntu/shared`.

Start by SSH'ing into the server and installing Docker if it not already installed. Since the ELB has a verified SSL certificate the local server will use a self-signed certificate for easy deployment. Ensure that the user has root privileges and run the commands. The [nginx.conf](https://github.com/zeagler/tangerine/blob/master/nginx.conf) file is used as-is, the [config.yml.example](https://github.com/zeagler/tangerine/blob/master/config.yml.example) file is filled out according to the `configuration` wiki page [12]
```
sudo apt-get update
sudo apt-get install -y curl git openssl
git pull https://github.com/zeagler/tangerine.git /home/ubuntu/shared/tangerine
curl -sSL https://get.docker.com/ | sh
openssl req -x509 -newkey rsa:4096 -keyout /home/ubuntu/shared/tangerine/key.pem -out /home/ubuntu/shared/tangerine/cert.pem -nodes -subj '/CN=localhost'

sudo docker run -d --name postgres --restart always -p 5432:5432 -e POSTGRES_PASSWORD=postgres /home/ubuntu/shared/tangerine/postgres:/var/lib/postgresql/data postgres:latest
sudo docker run -d --name tangerine --restart always --link postgres:postgres -e "AWS_DEFAULT_REGION=us-east-1" -e "TZ=US/Eastern" -v /home/ubuntu/shared/tangerine/config.yml:/tangerine/config.yml -v /home/ubuntu/shared/tangerine/cert.pem:/tangerine/cert.pem -v /home/ubuntu/shared/tangerine/key.pem:/tangerine/key.pem zeagler/tangerine:0.2
sudo docker run -d --name nginx --restart always --link tangerine:tangerine -p 80:80 -p 443:443 -v /home/ubuntu/shared/tangerine/nginx.conf:/etc/nginx/nginx.conf -v /home/ubuntu/shared/tangerine:/tangerine -v /home/ubuntu/shared/tangerine/nginx/:/var/log/nginx/ nginx:latest
```

*The postgres container is backed up on the EFS so it can be migrated from server to server.

While you are on the host, take a moment to add authorized users to Tangerine. See [Access Control](https://github.com/zeagler/tangerine/wiki/Access-Control#how-to-add-a-user) to learn how GitHub authentication works and how to add a user.

After running the above commands Tangerine should be available at the Route53 address. To start using Tangerine reference the `Using the web interface` wiki page [7]

For starting an agent see the `Agent` wiki page [13] 

### Local Deployment
You can, of course, deploy it locally for testing or demo purposes. Pull the GitHub repository and the docker container. If you don't want to use Docker you can run using the source files, check [Docker Image and Environment](https://github.com/zeagler/tangerine/wiki/Docker-Image-and-Environment) to ensure your environment is setup with all the required dependencies. Take note that without Docker you will only be able to use the server portion and will not be able to execute tasks.

#### With Docker
Create the `config.yml` file according to the `configuration` wiki page [12]  
At the time of writing this, Nginx is still required because the static files are are not served by CherryPy. This is an option that will be possible in the future.
```
git pull https://github.com/zeagler/tangerine.git /home/user/tangerine
openssl req -x509 -newkey rsa:4096 -keyout /home/user/tangerine/key.pem -out /home/user/tangerine/cert.pem -nodes -subj '/CN=localhost'

sudo docker run -d --name postgres --restart always -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres:latest
sudo docker run -d --name tangerine --restart always --link postgres:postgres -e "TZ=US/Eastern" -v /home/user/tangerine/config.yml:/tangerine/config.yml -v /home/ubuntu/shared/tangerine/cert.pem:/tangerine/cert.pem -v /home/ubuntu/shared/tangerine/key.pem:/tangerine/key.pem zeagler/tangerine:0.2
sudo docker run -d --name nginx --restart always --link tangerine:tangerine -p 80:80 -p 443:443 -v /home/ubuntu/shared/tangerine/nginx.conf:/etc/nginx/nginx.conf -v /home/ubuntu/shared/tangerine:/tangerine -v /home/ubuntu/shared/tangerine/nginx/:/var/log/nginx/ nginx:latest
```

#### Without Docker
Check [Docker Image and Environment](https://github.com/zeagler/tangerine/wiki/Docker-Image-and-Environment) to ensure your environment has all the dependencies needed by Tangerine, and create the `/home/user/tangerine/config.yml` file according to the `configuration` wiki page [12].
```
git pull https://github.com/zeagler/tangerine.git /home/user/tangerine
openssl req -x509 -newkey rsa:4096 -keyout /home/user/tangerine/key.pem -out /home/user/tangerine/cert.pem -nodes -subj '/CN=localhost'

python /home/user/tangerine/tangerine.py server

sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
sudo mv /home/user/tangerine/nginx.conf  /etc/nginx/nginx.conf
sudo /etc/init.d/nginx start
```
Nginx is required until a [future commit adds a feature](https://github.com/zeagler/tangerine/issues/39) to switch static file serving between CherryPy or Nginx. Make sure the `nginx.conf` file is updated with [required changes.](https://github.com/zeagler/tangerine/wiki/Installation-and-Setup#nginx)