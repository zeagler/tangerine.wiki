This page explains what the Tangerine Agent does and how it works.

* [Role of the Agent](https://github.com/zeagler/tangerine/wiki/agent#role-of-the-agent)
* [Configure an Agent](https://github.com/zeagler/tangerine/wiki/agent#configure-an-agent)
* [Execution of Tasks](https://github.com/zeagler/tangerine/wiki/agent#execution-of-tasks)
* [Metric and Statistic Collection](https://github.com/zeagler/tangerine/wiki/agent#metric-and-statistic-collection)
* [Log Collection](https://github.com/zeagler/tangerine/wiki/agent#log-collection)
* [How to start an Agent](https://github.com/zeagler/tangerine/wiki/agent#how-to-start-an-agent)

***

### Role of the Agent
The agent is used by Tangerine to start a task on a host. As each task is executed inside of a Docker container, the agent will be in direct communication with the Docker socket on each host. As a task is running the agent will record the container log to disk and collect container metrics that will be stored in the database. When the container reaches a status of `Exited` the agent will retrieve the exit code and report to the central server. The central server will then look at the exit code and determine if the task was successful or if it failed. If the task failed the server will use the restart rules from the task definition to determine what should be done.

When an agent is started it will communicate the host address, port, instance-id, and instance-type to the central server. If the development option is set to `True` generic values will be reported.

### Configure an Agent
The agent will use the same [configuration file](https://github.com/zeagler/tangerine/wiki/configuration) as the central server. The file should be available to every instance of Tangerine, either through a shared folder or by creating a copy of the file when the host is initiated.

### Execution of Tasks
The agent will pop the first task from the pending task queue using the query `SELECT id FROM ready_queue LIMIT 1;` It will then retrieve the entire task definition from the `task` table and begin execution by starting a Docker container using the information from the task definition. If the Docker image is not available on the host it will be pulled using the registry credentials from the [Docker configuration options.](https://github.com/zeagler/tangerine/wiki/configuration#docker) Upon starting the task a copy of the task definition and the start time is recorded in `task_history` as a run. If the user requests a stop, disable, or misfire of a running task the agent will send a signal to the container to stop execution.

If a host is terminated during a task's execution, which can happen frequently using spot instances, the central server will mark the run as a `Host Failure` and insert the task back into the pending queue if the restart rules allow it. If an agent is unexpectedly terminated, but the host is still up, another agent will be started to take it's place. As of v0.2.1 the agent will not resume previous tasks and will be forced to terminate the running containers and restart any tasks. Refer to [this issue for progress on agent resumption.](https://github.com/zeagler/tangerine/issues/41)

### Metric and Statistic Collection
The Tangerine Agent will use the Docker API to gather container metrics at a regular interval. This interval is set at 3 seconds. As of v0.2.1 it is not configurable. The statistics gathered by the agent are CPU, memory, network usage and disk usage. All of these are recorded in the database under the `task_history` table, which is used to store the information of each run. After the task has completed, the time elapsed and the maximum value of each metric is recorded. The metrics for each run can be viewed in the `History` tab of the web interface.

### Log Collection
The Tangerine Agent will use the Docker CLI to record container logs to disk. Because of instabilities in the `docker-py` python package, using the host's shell and invoking the Docker CLI command provides a dependable way to stream the logs of long running containers to a file. It is recommended that [the directory used to store logs](https://github.com/zeagler/tangerine/wiki/configuration#docker) be a shared file system, such as EFS or NFS, that is also available on the central server. As of v0.2.1 this is the only way to guarantee logs are available through the web interface in real-time.

### How to start an Agent
The agent is recommended to be ran from the provided docker image, see [the Setup pages](https://github.com/zeagler/tangerine/wiki/Installation-and-Setup) if you prefer to run the agent outside of Docker. Remember that the execution of tasks require Docker, so Docker must be installed on the host.

```
docker run -d \
           -e "TZ=US/Eastern" \
           -v /home/ubuntu/shared/tangerine/config.yml:/tangerine/config.yml \
           -v /var/run/docker.sock:/var/run/docker.sock \
           zeagler/tangerine:0.2 \
             python tangerine.py agent
```
The above command will start an agent container. The timezone is set as desired, the configuration file is mounted, and the Docker socket is mounted. The Docker socket must be mounted for the container to send commands to the host's Docker daemon. If the Agent is being ran outside of Docker the command `python tangerine.py agent` will start the Tangerine agent.