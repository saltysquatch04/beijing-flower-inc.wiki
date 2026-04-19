This page verifies that all components are installed, configured, and communicating
correctly with each other. Complete this page only after all previous deployment
pages have been finished.

---

## Verify All Services Are Running

Before running any integration tests, confirm every service is active:

```bash
sudo systemctl status apache2
sudo systemctl status mysql
sudo docker ps
```

All three should show `active (running)`. If any service is not running, return
to its dedicated deployment page and resolve the issue before continuing.

---

## Verify Database Connectivity

Confirm MySQL is accessible with the application credentials defined in the `.env` file:

```bash
mysql -u [DATABASE_USER] -p[DATABASE_PASSWORD] -e "USE [DATABASE_NAME]; SHOW TABLES;"
```

The output should list the tables created by the initialization script. If the
connection fails, verify the credentials in `/var/www/html/.env` match those
created during the MySQL setup.

---

## Verify the Frontend Loads

Open a browser and navigate to:
http://[VM_HOSTNAME_OR_IP]:[APACHE_PORT]

At this stage, with MySQL configured, the login page should load without any
database connection errors. Confirm the following:

- [ ] The page redirects correctly to `views/loginpage.php`
- [ ] No database connection errors are displayed
- [ ] The login form renders correctly

If errors persist, check the Apache error log:

```bash
sudo tail -f /var/log/apache2/error.log
```

---

## Verify n8n is Accessible

Open a browser and navigate to the n8n UI:
http://[VM_HOSTNAME_OR_IP]:[N8N_PORT]

Confirm the following:

- [ ] The n8n login page loads
- [ ] You can log in with the admin credentials set during deployment
- [ ] All imported workflows are visible and show a status of **Published**

If any workflow shows an error state, open it and check the node configuration
before continuing.

---

## Verify n8n Credentials

Before triggering any workflow, confirm all credentials are correctly configured:

1. Log into the n8n UI
2. Go to **Settings → Credentials**
3. Verify the following credentials are present and show no errors:

| Credential Name       | Type              |
|-----------------------|-------------------|
| [MySQL Credential]    | MySQL             |
| [Azure OpenAI Credential] | Azure OpenAI  |
| [Email Credential] | Gmail SMTP Connection               |

If any credential shows an error, return to [[n8n Installation & Configuration]]
and verify the values entered.

---

## Final Checklist

Do not proceed to [[Backout Plan]] or sign off on the deployment until every
item below is complete.

- [ ] Apache2, MySQL, and n8n are all showing `active (running)`
- [ ] Database is accessible with application credentials and tables are present
- [ ] Login page loads at `http://[VM_HOSTNAME_OR_IP]:[APACHE_PORT]` without errors
- [ ] n8n UI is accessible and all workflows are active
- [ ] All n8n credentials are configured and show no errors