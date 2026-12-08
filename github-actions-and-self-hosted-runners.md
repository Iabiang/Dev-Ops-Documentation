# GitHub Actions

GitHub Actions is a continuous integration and continuous delivery (CI/CD) platform that allows you to automate your build, test, and deployment pipeline.

# Self-Hosted Runners
A self-hosted runner is a system that you deploy and manage to execute jobs from GitHub Actions on your server or system.

Self-hosted runners offer more control of hardware, operating system, and software tools than GitHub-hosted runners provide.

## Prerequisites
* You must have access to the machine you will use as a self-hosted runner in your environment.
* To add a self-hosted runner to a user repository, you must be the repository owner. For an organization repository, you must be an organization owner or have admin access to the repository. 

## Adding self-hosted runners

* On GitHub.com, navigate to the main page of the repository.

* Under your repository name, click &#9881; Settings

![settings](images/settings.png)

* In the left sidebar, click &rtri; Actions, then click Runners.

* Click New self-hosted runner.

* Select the operating system image and architecture of your self-hosted runner machine.

![runners](images/runners.png)

* Open a shell on your self-hosted runner machine and run each shell command in the order shown.

![download](images/download.png)

* Running the config script to configure the self-hosted runner application and register it with GitHub Actions.

![Configure](images/Configure.png)

* Running the config script will connect to GitHub

![connect_github](images/connect_github.png)

* Runner Registration

You'll be prompted with the following

![registration](images/registration.png)

*NOTE: Provide a suitable name for the runner, and you can either enter a label in the shell or add it within GitHub.*

## Checking that your self-hosted runner was successfully added

The self-hosted runner application must be active for the runner to accept jobs. When the runner application is connected to GitHub and ready to receive jobs, you will see the following message on the machine's terminal.

```
√ Connected to GitHub

2023-01-01 05:45:56Z: Listening for Jobs
```
## The runner and its status are now listed under "Runners".

Navigate to the following :

<font color="green">*Settings &#8594; &rtri; Actions &#8594; Runners*</font>


![Alt text](images/image.png)

As evident, the status of `"app-test"` is currently `"Offline"`. To activate the runner, you will need to execute the `./run.sh` command on the server where the self-hosted runner is installed. 

Therefore, each time a new `pull request` (PR) is created, you'll have to initiate the command manually to start the action runners.

To solve this problem, you can configure the self-hosted runner application as a service to automatically start the runner application when the machine starts

## Configuring the self-hosted runner application as a service:

For Linux systems that use systemd, use the svc.sh script that is created after successfully adding the runner to install and manage using the application as a service.

On the runner machine, open a shell in the directory where you installed the self-hosted runner application. Use the commands below to install and manage the self-hosted runner service.

### 1. Installing the service
Stop the self-hosted runner application if it is currently running.

Install the service with the following command:

```
sudo ./svc.sh install
```
Alternatively, the command takes an optional user argument to install the service as a different user.

```
./svc.sh install USERNAME
```
### 2. Starting the service
Start the service with the following command:

```
sudo ./svc.sh start
```

### 3. Checking the status of the service
Check the status of the service with the following command:

```
sudo ./svc.sh status
```
### 4. svc.sh help command
The command `sudo ./svc.sh help` is used to provide information about the usage and available commands of the svc.sh script.
```
sudo ./svc.sh help
```
The following output will be displayed:
```
Usage:
./svc.sh [install, start, stop, status, uninstall]
Commands:
   install [user]: Install runner service as Root or specified user.
   start: Manually start the runner service.
   stop: Manually stop the runner service.
   status: Display status of runner service.
   uninstall: Uninstall runner service.
```
## Adding a label for the Runner
Here, we add the label "dev" as this label will be used for the development server.

![add_label](images/add.png)

As we can see the Runners `app-dev` have a label called `dev`.

![label](images/label.png)

## Where is a label used?
For the `app-dev` navigate to:

```
.github/workflows/pull_request.dev.yml
```
Labels are values used with the runs-on: key in your workflow's YAML to send jobs to specific runners.

![add_label](images/runs.png)