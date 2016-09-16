This wiki page provides information about the environment required to run Tangerine's server and agent

***

Tangerine's Docker image is based on the official alpine linux image. This was chosen to reduce the size of the image. If Tangerine is being ran outside of Docker the system will need all of the following dependencies installed and available.

### UNIX Binaries and Packages
Python 2 - As of v0.2.1 python 2 is used.  
ca-certificates - is required for Tangerine to use SSL connections  
postgresql-dev - For psycopg2 to create a connection to the postgres database  
py-pip - to install the python packages  
tzdata - for Tangerine to recognize different timezones  

gcc , musl-dev, python-dev - These are required in the Docker container to build psycopg2, these may also be needed if Tangerine is being installed outside of Docker.

### Python Packages
boto3 - This allows Tangerine to send commands to AWS  
cattle - Deprecated - Allowed Tangerine to send commands to Rancher  
cherrypy - Serves the web interface  
croniter - Reads cron configurations and finds next occurrence  
docker-py - Allows Tangerine to communicate with the Docker socket on a host  
mako - Template for HTML used by the wed interface  
psycopg2 - Allows Tangerine to query a postgres database  
pyyaml - Parses YAML files  

### Steps to setup environment
1. Install all of the binaries
    ```
    apk add --no-cache --update \
            ca-certificates \
            gcc \
            musl-dev \
            postgresql-dev \
            python \
            python-dev \
            py-pip \
            tzdata
    ```
If Tangerine is not being installed on an Alpine Linux machine, use the package manager included for the installed Linux distribution. The Docker image uses the option `--no-cache` to ensure that only the requested packages are downloaded and no other information is stored. The Docker image also uses `--update` as the alpine image comes with an empty cache.

2. Install all of the python packages
    ```
    pip install boto3 \
                cattle \
                cherrypy \
                croniter \
                docker-py \
                mako \
                psycopg2 \
                pyyaml
    ```

3. Remove the packages used to build psycopg2 as they are no longer needed.  
    ```
    apk del --purge \
            gcc \
            musl-dev \
            python-dev \
            py-pip
    ```

4. Remove any cached objects to reduce the size of the Docker image
    ```
    rm -rf /var/cache/apk/*
    rm -rf /root/.cache/pip
    ```

5. Create a directory for Tangerine's files  
    `mkdir /tangerine`

6. Copy Tangerine files to the same directory
    ```
    COPY *.py README.md /tangerine/
    COPY UI /tangerine/UI
    ```
    
7. Set the working directory and default command of the Docker container.
    ```
    CMD ["python", "tangerine.py"]
    WORKDIR /tangerine
    ```

### Starting Tangerine
To start Tangerine with the Docker image run the following command:
`docker run -d --name tangerine --restart always -e "AWS_DEFAULT_REGION=us-east-1" -e "TZ=US/Eastern" -v /home/ubuntu/shared/tangerine/config.yml:/tangerine/config.yml zeagler/tangerine:0.2 [command]`

To run Tangerine outside of Docker:
`python tangerine.py [command]`

Where `[command]` is one of:
* `server` will start the server, including the web interface
* `agent` starts the agent
* `web` starts only the web interface

In either situation you will need to ensure that Tangerine has a proper `config.yml` file in the same folder as the python file. Reference the `Configuration` wiki page [12] to see how it should be setup.