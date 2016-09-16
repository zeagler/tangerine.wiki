##Current Version 0.2.0

**Note: Release dates and included features are subject to change**  
**As this is a "one man" development effort, prospective deadlines should not be relied on**

### 0.2.1 - September 22nd 2016
* [AJAX redirects to login page on session expiration](https://github.com/zeagler/tangerine/issues/10)
* [Task names are truncated](https://github.com/zeagler/tangerine/issues/11)
* [Logs are stored and viewable in the web interface](https://github.com/zeagler/tangerine/issues/20)
* **NEW** Host configurations allow Tangerine to create instances outside of spot requests. This allows a user to create different instances that satisfy the requirements of different tasks. Instance type, user-data, and any other EC2 option can be set in a host configuration. Each task can accept a default host configuration or define a host configuration that is best suited for it.
* Scaling functionality has been reconstructed to support the above host configuration feature
* [An initial Admin panel exists to manage host configurations](https://github.com/zeagler/tangerine/issues/15)

### 0.2.2 - October 2016
* [Master job to manage a series of tasks](https://github.com/zeagler/tangerine/issues/34)
* [Manually scale the infrastructure](https://github.com/zeagler/tangerine/issues/43)
* [Agents that get restarted can resume managing tasks from a previous agent](https://github.com/zeagler/tangerine/issues/41)
* [The UI warns you about errors when adding or updating tasks](https://github.com/zeagler/tangerine/issues/14)
* [If a task is blocked the interface warns you](https://github.com/zeagler/tangerine/issues/23)
* [Settings are backed up in the database and can be altered from the admin console](https://github.com/zeagler/tangerine/issues/27)
* [The admin panel has an area to manage authorized users](https://github.com/zeagler/tangerine/issues/15)
* [Agents monitor spot instances for the two minute warning](https://github.com/zeagler/tangerine/issues/36)

### 0.2.3 - November 2016
* [Multiple tasks can run on a single host if the available resources permit it](https://github.com/zeagler/tangerine/issues/40)
* [All credentials stored server-side are secured](https://github.com/zeagler/tangerine/issues/38)
* [Updating tangerine is an easy process](https://github.com/zeagler/tangerine/issues/37)

### 0.3.0
* Admin panel is fully functional and complete
* Tasks display a historic analysis of all the previous runs and shows how performance changed over time.
* Tangerine can be deployed in an HA setup

### 0.3.5
* Spot instance scaling is more intelligent. Tangerine will look at the current spot prices and predicted spot prices to find the cheapest instance type that has a low probability of termination.
* Tangerine can look at historical runs to suggest resource needs and create a scaling policy that minimizes cost.

### 0.5.0
* CLI exists
* API is complete
* System agnostic. Tangerine can run on any machine
    - Linux: with or without Docker
    - Windows/Mac: without Docker, running commands directly on the host
* Cloud agnostic.
    - Tangerine can scale out to different cloud providers to find the lowest price
    - Tangerine can use AWS lambda to execute tasks in a serverless environment
    - Tasks can be ran on dedicated servers from any provider
    - Tasks can be ran with on-premises machines

### 0.6.0
* Options for different DBMS are available
* Initial setup wizard for easy deployment
* Different authorization methods are available

### 1.0.0
* Tangerine has a management system for secrets. Tasks can access the secrets without using a third party applications.