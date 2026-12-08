# Backup Process for Sim and PTS Applications
The backup process for both the Sim Application and the PTS Application has been successfully executed on server `10.10.0.130`.

### Server Connection Information
```
Ip-Address = 10.10.0.130
Username   = sonicbolt
Password   = admin*123
```
# Backup Process

The backup process is achieved through a custom script and a set of cron jobs, ensuring systematic and timely data preservation:

## Script (backup_script.sh && backup_latest_script.sh ):

### 1. Backup Directory Creation: 
* The script begins by creating a directory to store the backup. 

* This directory is named with the current date, ensuring that each backup has a unique and timestamped folder.

### 2. Variable Definitions: 

* The script defines several variables, including your GitHub username, repository name, server details, and backup paths. 

### 3. Navigation to Backup Directory: 

* The script navigates to the newly created backup directory in preparation for cloning the GitHub repository into it. 

* If the directory doesn't exist, the script exits to avoid errors.

### 4. GitHub Repository Cloning:

* It uses the `git clone` command to copy the GitHub repository to the backup directory. The repository is cloned with its full history. 

* This effectively creates a snapshot of the GitHub repository at this point in time and stores it in the backup directory.

### SUMMARY
The script essentially automates the creation of a dated backup directory and clones the GitHub repository into it, giving you a versioned snapshot of your repository on your server. This helps ensure data integrity and provides a history of your code over time.

## Cron Jobs:

### First Set of Cron Jobs (Weekly Backups):
Open your crontab by running the following command:
```
crontab -e
```
The following lines are scheduled for the backup job to run every week:
```less
0 0 * * 0 /home/sonicbolt/sim-main/backup_script.sh
0 0 * * 0 /home/sonicbolt/pts-main/backup_script.sh
```
Two cron jobs are configured to run at midnight (00:00) every Sunday. They execute the `backup_script.sh` for two different GitHub repositories <font color="yellow"> "sim-main"</font> and <font color="yellow">"pts-main"</font>.

### Second Set of Cron Jobs (Daily Backups):

Two more cron jobs are set to run daily at midnight (00:00) without specific day restrictions.
```less
0 0 * * * /home/sonicbolt/sim-main/backup_latest_script.sh
0 0 * * * /home/sonicbolt/pts-main/backup_latest_script.sh
```
They execute a different script, `"backup_latest_script.sh"`, for two different repositories <font color="yellow"> "sim-main"</font> and <font color="yellow">"pts-main"</font>.
The script and cron jobs work together to automate the creation of regular backups for specific GitHub repositories on the server. 


### SUMMARY
These crontab entries are used to automate the execution of backup scripts. The scripts are run at specified times and days, allowing you to create regular backups of your data. The first two entries run weekly on Sundays, while the last two entries run daily. This ensures that backups are performed on a regular schedule .
