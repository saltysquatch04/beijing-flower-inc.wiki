## Create the Images Directory

Create the directory used by n8n to store images and set the correct ownership:

```bash
sudo mkdir -p /var/www/html/flower-images
sudo chown -R 1000:1000 /var/www/html/flower-images
```

> **Note:** n8n runs as user `1000` inside the Docker container. The directory must
> be owned by `1000` so the container can read and write files to it correctly.

## Run the Docker Compose File

Create a `docker-compose.yml` file in your working directory and add the following content,
replacing all placeholders with the correct values:

```yaml
services:
  n8n:
    container_name: n8n
    image: n8nio/n8n
    restart: always
    ports:
      - "[Your Custom Port]:5678"
    environment:
      - N8N_HOST=[Your n8n host] #ex. n8n.example.com
      - N8N_PORT=5678
      - N8N_PROTOCOL=http #https if you have that configured
      - N8N_FILE_WATCH_USE_POLLING=true
      - WEBHOOK_URL=[Your webhook URL] #https://n8n.example.com/
      - N8N_PATH=/
      - N8N_LISTEN_ADDRESS=0.0.0.0
    volumes:
      - n8n_data:/home/node/.n8n
      - /var/www/html/flower-images:/files
volumes:
  n8n_data:
    name: n8n_data
```

Start the container:

```bash
docker compose up -d
```

---

## n8n General Setup

1. Create an account by providing your email and password — this account will be used to host the workflows
2. Log into your account to complete the setup — this is the free community edition
3. Pull the following four workflow files from the repository to the local file system:
   - [Team Beijing - General Workflow.json](https://github.com/saltysquatch04/beijing-flower-inc/blob/main/backend/n8n/Team%20Beijing%20-%20General%20Workflow.json)
   - [Daily Summary Flow.json](https://github.com/saltysquatch04/beijing-flower-inc/blob/main/backend/n8n/Daily%20Summary%20Flow.json)
   - [Weekly Summary Flow.json](https://github.com/saltysquatch04/beijing-flower-inc/blob/main/backend/n8n/Weekly%20Summary%20Flow.json)
   - [Team Beijing - System Health Examination Workflow.json](https://github.com/saltysquatch04/beijing-flower-inc/blob/main/backend/n8n/Team%20Beijing%20-%20System%20Health%20Examination%20Workflow.json)

### Importing Workflows

Repeat the following steps for each of the four workflow files:

1. From the n8n homepage, click **Create Workflow** in the top right corner
2. From the workflow creation page, click the **three dots button** in the top right corner
3. Select **Import from URL…**
4. Select the workflow file you want to import
5. After the import finishes, update the workflow name and tag in the top left corner

---

## n8n Workflow Credentials Setup

> **Note:** Each credential only needs to be set up once. All workflows share the same credentials.

### All Mail Nodes — Email Account

| Field            | Value |
|------------------|-------|
| User             | [Your email address used to send emails] |
| Password         | [Your email's app password] |
| Host             | [Your SMTP host — our configuration used `smtp.gmail.com`] |
| Port             | [Our configuration used `465`] |
| SSL/TLS          | [Our configuration enabled SSL/TLS] |
| Client Host Name | N/A |

For generating a Gmail app password refer to:
[https://support.google.com/mail/answer/185833?hl=en](https://support.google.com/mail/answer/185833?hl=en)

For n8n Send Email credential documentation refer to:
[https://docs.n8n.io/integrations/builtin/credentials/sendemail/#related-resources](https://docs.n8n.io/integrations/builtin/credentials/sendemail/#related-resources)

### All AI Agent Nodes — Azure OpenAI

| Field            | Value |
|------------------|-------|
| API Key          | Refer to [[Azure OpenAI GPT-4.1 Setup]] for API key generation|
| Resource Name    | Refer to [[Azure OpenAI GPT-4.1 Setup]] for Resource Name |
| API Version      | Refer to [[Azure OpenAI GPT-4.1 Setup]] for API Version |
| Endpoint         | Refer to [[Azure OpenAI GPT-4.1 Setup]] for Endpoint |
| Allowed HTTP Request Domains | All |

### All Database Nodes — MySQL Account

| Field            | Value |
|------------------|-------|
| Host             | [Your virtual machine's IP or hostname] |
| Database         | [Your database name] |
| User             | [Your MySQL username] |
| Password         | [Your MySQL password] |
| Port             | `3306` |
| Connect Timeout  | `10000` |
| SSL              | Off |
| SSH Tunnel       | Off |

For n8n MySQL credential documentation refer to:
[https://docs.n8n.io/integrations/builtin/credentials/mysql/#related-resources](https://docs.n8n.io/integrations/builtin/credentials/mysql/#related-resources)

### Publish and Activate Workflows

After configuring all credentials, publish each workflow to reflect the latest changes
and turn it on using the toggle in the top right corner of the workflow editor.

---

## Checklist

Do not proceed to [[System Integration & Verification]] until every item below is complete.

- [ ] Docker installed and running
- [ ] Docker Compose file created with all placeholders filled in and container started
- [ ] n8n account created and setup completed
- [ ] All four workflow JSON files imported and named correctly
- [ ] Email credential configured for all Mail nodes
- [ ] Azure OpenAI credential configured for all AI Agent nodes
- [ ] MySQL credential configured for all Database nodes
- [ ] All workflows published and set to active