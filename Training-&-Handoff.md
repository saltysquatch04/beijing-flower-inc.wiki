This page is intended for support personnel responsible for maintaining the system
after deployment. End user documentation is covered separately in the project
documentation. If you are an end user, refer to the user documentation instead.

---

## Service Management

Use the following commands to manage each application service.

### Apache2

```bash
sudo systemctl status apache2   # Check status
sudo systemctl start apache2    # Start
sudo systemctl stop apache2     # Stop
sudo systemctl restart apache2  # Restart
```

### MySQL

```bash
sudo systemctl status mysql     # Check status
sudo systemctl start mysql      # Start
sudo systemctl stop mysql       # Stop
sudo systemctl restart mysql    # Restart
```

### n8n

```bash
sudo docker ps       # Check status
sudo docker start n8n        # Start
sudo docker stop n8n         # Stop
sudo docker restart n8n      # Restart
```

---

## n8n Workflow Management

### Accessing the n8n UI

Navigate to the following URL in a browser:
http://[VM_HOSTNAME_OR_IP]:[N8N_PORT]

Log in with the n8n admin credentials established during deployment.

### Checking Execution History

1. Log into the n8n UI
2. Open the relevant workflow
3. Click **Executions** in the left sidebar to view the history of all runs
4. Click any individual execution to see its full input, output, and error details

### Manually Triggering a Workflow

1. Open the workflow in the n8n UI
2. Click **Execute Workflow** in the top right corner
3. Verify the execution completes successfully in the Executions panel

### Re-Importing a Workflow from the Repository

If a workflow becomes corrupted or needs to be restored to its original state,
first pull the latest version of the repository to ensure you are using the most
up-to-date workflow file:

```bash
cd /opt/<project> && sudo git pull origin main
```

Then re-import the workflow from the n8n UI:

1. Log into the n8n UI
2. Click **Add Workflow → Import from File**
3. Select the relevant `.json` file from `/opt/<project>/workflows/`
4. Save and verify the workflow is active

### Updating Credentials

If the Azure OpenAI API key or database password changes, update the credentials
in both the `.env` file and n8n.

**Update the .env file:**

```bash
sudo nano /var/www/html/.env
```

Update the relevant value, save the file, then restart Apache:

```bash
sudo systemctl restart apache2
```

**Update n8n credentials:**

1. Log into the n8n UI
2. Go to **Settings → Credentials**
3. Find the relevant credential and click to edit it
4. Update the value and save

---

## What Requires Developer Involvement

The following tasks are outside the scope of support personnel and require
the development team:

- Adding or modifying n8n workflows beyond re-importing from the existing repository files
- Changes to the database schema
- Deploying a new version of the frontend
- Modifying Apache or n8n configuration beyond what is documented in this wiki
- Any changes to the Azure OpenAI model deployment

---

## Further Reference

For log locations, common issues, and troubleshooting guidance refer to the project system documentation:

- [[Log Locations]]
- [[Common Failures and Solutions]]