**`Jobs` will not be available until a [future version adds the feature](https://github.com/zeagler/tangerine/issues/34)**

* [Tasks](https://github.com/zeagler/tangerine/wiki/Tasks-and-Jobs#tasks)
  * [What is a task?](https://github.com/zeagler/tangerine/wiki/Tasks-and-Jobs#what-is-a-task)
  * [Task Definition](https://github.com/zeagler/tangerine/wiki/Tasks-and-Jobs#task-definition)
  * [Dependencies](https://github.com/zeagler/tangerine/wiki/Tasks-and-Jobs#dependencies)
  * [Cron Scheduling](https://github.com/zeagler/tangerine/wiki/Tasks-and-Jobs#cron-scheduling)
  * [Error Handling](https://github.com/zeagler/tangerine/wiki/Tasks-and-Jobs#error-handling)
  * [What is a run?](https://github.com/zeagler/tangerine/wiki/Tasks-and-Jobs#what-is-a-run)
* [Jobs](https://github.com/zeagler/tangerine/wiki/Tasks-and-Jobs#jobs)
  * [What is a job?](https://github.com/zeagler/tangerine/wiki/Tasks-and-Jobs#what-is-a-job)
  * [Tags](https://github.com/zeagler/tangerine/wiki/Tasks-and-Jobs#tags)
  * [Runs](https://github.com/zeagler/tangerine/wiki/Tasks-and-Jobs#runs)

***

### Tasks
#### What is a task?
A task is a piece of a work that contributes to a project. These pieces can be small or large chunks of the entire procedure. Tangerine encourages a modular approach to the workflow and is intended to manage many tasks, which can be executed in parallel or as dependencies are met.

#### Task Definition
A task definition is the combination of a Docker container configuration, scheduling rules, and error handling rules. This includes the Docker image to run, the command or entrypoint to execute, the environment variables and data volume mounts, the task's dependencies, the recurring cron schedule, and instructions for how Tangerine should respond to a failure.

#### Dependencies
A dependency can be a task or group of tasks that must reach a successful state in order for the dependent task to begin execution. This can be used to prevent a task from running before the workflow is ready, or to enforce a specific order of execution. If a task fails, or otherwise does not get to a state of `success`, any task that has it listed as a dependency will be blocked and will not be eligible for execution. The task will continue to wait for all of it's dependencies to succeed.

#### Cron Scheduling
Each task can have a cron schedule that determines how often it should reoccur. When a task is created, updated or completes execution, Tangerine uses the cron schedule to calculate the task's `next_run_time` as an epoch timestamp. When the current time passes the `next_run_time` the task is moved to the waiting queue where it will wait for it's dependencies to succeed. Each dependency's `next_run_time` is checked to ensure that task's who share a cron schedule are executed in the proper order.

#### Error Handling
**As of v0.2.1 error handling is limited to restarting**  
When a task fails the exit code is retrieved. Tangerine looks at the restart rules from the task definition to see if the exit code is eligible for a restart of the task. After the maximum failure limit Tangerine will stop restarting a task and alert a user via Slack. This error handling works best if the application used allows for custom error codes that give the user and Tangerine information about the error.

#### What is a run?
A run is a snapshot of a task definition at the time of execution. In addition to all the information about a task; the details about the execution are also recorded. This includes the user or service that queued the task, the agent and host that executed the run, the result of the execution, the metrics and statistics of the execution, as well as the start time, completion time and elapsed time. Every run is kept in the database until an administrator purges the task. Runs can be viewed from the `History` tab of the web interface.

### Jobs
#### What is a job?
A job is a series of tasks that share a configuration and schedule. Job's are used to manage a work flow that is comprised of many smaller tasks. Using a job isolates a group of tasks, allowing the users to better visualize, organize and manage a project in Tangerine.

#### Tags

#### Runs
