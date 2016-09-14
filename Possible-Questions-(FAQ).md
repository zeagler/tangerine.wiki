### Tangerine Terminology
##### What is a `task`?
In the scope of Tangerine 0.2.1, a task is a docker container definition with scheduling rules. This includes the image, command or entrypoint, environment variables, data volumes, it's dependencies, the recurring cron schedule, and any restart or error handling rules.

##### What is a `run`?
A run is a snapshot of a task at the time of execution. Each run records metrics and statistics about the execution and saves the log. All of the above information can be viewed by a user to see how changes over time has affected the performance of a task.

##### What is a `host configuration`?
A host configuration is the blueprint for an EC2 host to use when creating a new host to run tasks. This includes instance type, user-data, VPC, IAM roles, and billing type (on-demand/spot-instance). Each task can select a host configuration that it is capable of running it, this ensures that tasks get an appropriate amount resources.

##### What is a `host`?
Any computer capable of running Docker and the Tangerine agent.

### Internal features
##### What is the `agent`
The agent is the part of Tangerine that communicate with the Docker socket on a host to create containers that execute tasks. It also records metrics of a container and the container log.

##### How intelligent is the spot instance bidding?
Not very intelligent. As Tangerine is still in the early stages of development this is not high priority. For now it will only creates a spot instance using instance types and maximum bid prices from a strictly defined `host configuration`. 

Future versions will allow a `lowest price` bidding feature that helps find the cheapest eligible cloud computing at the time of execution.

### Things that are required
##### Is Docker a requirement?
Yes, as of v0.1 Docker is the only way to execute a task. In a future version Docker may not be required, it would be an option along side executing tasks on the native host, with AWS lambda, or in other containerization tools like `rkt`. See the "Tangerine Roadmap" page [8] for the prospective version that will support this.

Docker is not a requirement for the server or agent, however it is recommended.

##### Is AWS the only supported cloud provider?
No, any host with Docker and the Tangerine agent can run a task. This can be on any cloud server or a local machine.

However, Amazon's EC2 instances are the only cloud hosts eligible for automatic scaling. Support for other cloud providers is planned. See the "Tangerine Roadmap" page [8] for the prospective version.

##### Is Rancher a requirement?
No, as of v0.2.0 Tangerine Agents communicate directly with the Docker socket to create and start containers. Before version 0.2.0 Rancher was the only way to start containers. 

Any use of Rancher in this wiki is a suggestion for starting and maintaining the Tangerine server and agents. Both can be started manually or automatically by other means (like user-data).

##### Is PostgreSQL the only supported DBMS?
Yes. Like above more options are planned, but this is at a lower priority.