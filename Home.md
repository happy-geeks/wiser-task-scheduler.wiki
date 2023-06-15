# Welcome to the wiser-task-scheduler wiki!

The Wiser Task Scheduler (WTS) is a tool to perform repeating tasks within a Windows Service. Tasks may vary, but for example there are setups for; 
* Processing imports prepared in Wiser 3
* Sending messages (e-mail/sms) prepared in Wiser 3
* Invoking REST APIs and processing their received data
* Executing queries on a MySQL database
* And many more! Read all the documentation to get familiar with all its functions

The WTS performs tasks described in an XML document. Multiple separate XML documents can be connected. We call such a document a 'configuration'. A configuration can contain multiple 'run schemes'. A run scheme indicates when the task should be executed, for example, continuously, daily, weekly or monthly. A run scheme can then contain multiple timeIds that determine the order of actions to be executed. The results of an action can then be used in a subsequent action. So you can set up very comprehensive services in a simple way. For example; by retrieving data from a REST API and then processing this data by executing a query.

So schematically:
* Configuration file (this can also be setup in Wiser 3)
    * Runscheme
        * Task

# How does the WTS work?
This section describes how the WTS works in general. Within the WTS, workers run to perform tasks. A worker is an extension of the `BackgroundService` class. Generally, the worker addresses an associated service when the worker is started, executed or stopped.

## Workers/Services

### Base worker

The `BaseWorker` is the base on which all other workers run. This is where the lifecycle is handled. The 'run scheme' determines when the worker can perform its tasks. The `BaseWorker` ensures that, when shutting down or in case of problems, the service does not crash and writes the information to the logs.

In addition, the `BaseWorker` provides a method to overwrite which is called as soon as the run scheme allows it. This method is implemented by the specific workers.

### MainWorker/MainService.

The `MainWorker/MainService` is responsible for managing configurations. In it, configuration files are read and, if necessary, ConfigurationWorkers are started or stopped. The `MainWorker/MainService` is also responsible for ensuring that configurations are stopped correctly when the WTS is shut down to prevent them from being stopped while performing actions.

The `MainWorker` is automatically started at application startup as a singleton.

### ConfigurationsWorker/ConfigurationsService.

The `ConfigurationsWorker/ConfigurationsService` is responsible for executing a 'run scheme' within a configuration. This includes;
* reading the actions associated with the given `timeID`
* requesting the required services for the action types to be executed
* actually executing the actions.
Executing the actions includes calling the appropriate 'action service' and keeping track of the returned 'result set'.

The `ConfigurationsWorker` is started by the `MainService`. A separate `ConfigurationsWorker` is started for each 'run scheme' in each configuration file. These are started within a scope on a separate thread; the scope persists as long as the `ConfigurationsWorker` is not stopped.

### CleanupWorker/CleanupService.

The `CleanupWorker/CleanupService` is responsible for cleaning up the WTS. This includes log files written to the server and the `wts_logs` table in the database. The cleanup is performed when the WTS is started and then executed depending on the run scheme set. By default, the cleanup is executed every night at 00:00 and logs older than 14 days are deleted.

The `CleanupWorker` is automatically started at application startup as a singleton.

## How to add a new worker
1. Create a new worker within the "Workers" folder and let it inherit from the `BaseWorker` class;
2. Add a constructor that expects at least an `IBaseWorkerDependencyAggregate` and pass it to the base constructor. This will automatically give the `BaseWorker` all the dependencies needed via the 'aggregate pattern';
3. Call `Initialize` in the constructor;
4. Implement the `ExecuteActionAsysnc` method, it will be called automatically by the `BaseWorker`;
5. Add the worker to `Program.cs` for dependency injection, depending on the type of worker:<br>**Global worker** (to be started directly): Add a hosted service to the `ConfigureHostedServices` method, for example `services.AddHostedService();`. The worker is started as a singleton;<br>**Worker to be started by a service**: Add a scoped service to the `ConfigureWtsServices` method, for example `services.AddScoped()`;. The worker can be requested through a service provider in a scope;
6. Write documentation for the new worker.