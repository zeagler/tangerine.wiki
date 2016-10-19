#### JSON
```
{
  "jobs": [{
    "name": "Job1",
    "command": "/start.sh",
    "image": "ubuntu:14.04",
    "cron": "0 5 * * *",
    "tasks": [
      {
        "name": "task1",
        "environment": [{"var1": "val1", "var2": "val2"}]        
      }
    ]
  }],
  "tasks": [
            {
                "name": "task1",
                "image": "ubuntu:16.04"
            }
           ]
}
```

#### YAML
```
jobs:
    -
        name: Job1
        command: /start.sh
        image: ubuntu:16.04
        cron: 0 5 * * *
        delay: 0
        datavolumes:
            /home/ubuntu/shared:/shared"
        tasks:
          -
            name: task1
            removed_parent_defaults: 
                - "dvl:/shared"
            tags:
                - "extract"
            environment: 
              variable1: value1  
              variable2: value2
          -
            name: task2
            environment: 
                variable1: value1
            dependencies:
                - "tag:extract"
                - "PreProcess"

tasks:
    -
        name: standalone
        image: workalone:1.0
        exitcodes: 0, 1, 2
        restartable: True
        datavolumes:
            /home/ubuntu/shared/file: /file
            /home/ubuntu/shared/files: /files
```

#### Fields:
`jobs` and `tasks`. These sections define jobs or stand alone tasks.

##### Job only:
`tasks` This will define all of the tasks that will be children of the job. These tasks do not need an image as they will inherit the jobs image. If the `image` field, or any field included in the job is also present in the child task, the field will be overridden with the task's value.

##### Children Task only:
`removed_parent_defaults` This is a list of inherited environment variables or data volumes that will be removed for the child. The proper notation for this is `env:variable1` where `variable1` is a key's name in the parent's `environment` section; or `dvl:/shared` where `/shared` is the value of a key-value pair from the parent's `datavolume` section.

##### Shared Fields:
Any field included in both the `job` entry and a child `tasks` entry will use the task's value

`name` The name of the task or job, must be unique. Tangerine will check for uniqueness before trying to add it.  
`image` The Docker image the tasks will use  
`cron` *Jobs and standalone tasks only.* Defines the cron schedule  
`command` The command that will be ran in the task's Docker container  
`entrypoint` The entrypoint that will be ran in the task's Docker container  
`description` A description of the task or job  
`environment` A list of key-value pairs that define the container's environment variables  
`datavolumes` A list of key(source)-value(destination) that define the container's volume mounts  
`dependencies` A list of task dependencies. This can be task names or tags using the `tag:` prefix  
`tags` A list of tags for a task  
`exitcodes` A comma separated string of recoverable exitcodes  
`restartable` A boolean indicating whether the task can be restarted on failure  
* If this is True for a job it will be restarted on it's cron schedule even if there were errors previously
* If this is False for a job it will require user interaction before returning to it's cron schedule

`max_failures` The retry limit if the task can restart  
`delay` The initial delay of a task  
`faildelay` The delay when a task is restarted after a failure  
`removed_parent_defaults` See `Children Task only` above  
`tasks` See `Job only` above  