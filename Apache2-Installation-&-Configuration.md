This page covers installing Apache2 and configuring it to serve the application
on a custom port with the correct document root and default page.

---

## Install Apache2

```bash
sudo apt install -y apache2
```

Verify Apache is running after installation:

```bash
sudo systemctl status apache2
```

---

## Configure the Custom Port

By default Apache listens on port 80. Update `ports.conf` to listen on the
application's custom port instead.

Open the file:

```bash
sudo nano /etc/apache2/ports.conf
```

Replace the existing `Listen 80` line with the custom port:

```apache
Listen [APACHE_PORT]
```

Save and close the file.

---

## Configure the Virtual Host

Open the default virtual host configuration file:

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

Update the file to match the following, replacing all placeholders with the correct values:

```apache
<VirtualHost *:[APACHE_PORT]>
    ServerName [VM_HOSTNAME_OR_IP]
    DocumentRoot /var/www/html

    DirectoryIndex views/loginpage.php

    <Directory /var/www/html>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/<project>_error.log
    CustomLog ${APACHE_LOG_DIR}/<project>_access.log combined
</VirtualHost>
```

---

## Verify Document Root Ownership

Apache should already own `/var/www/html` after a fresh install. Verify this
before proceeding:

```bash
ls -la /var/www/
```

The `html` directory should be owned by `www-data`. If it is not, correct it with:

```bash
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

---

## Create the .env File

The application requires a `.env` file in the document root containing
environment-specific configuration values. Create it now before copying
the frontend files over.

```bash
sudo nano /var/www/html/.env
```

Add the following values, replacing all placeholders with the correct values
confirmed with the dev team:

```env
DB_HOST=[IP Address or Hostname]
DB_NAME=[DATABASE_NAME]
DB_USER=[DATABASE_USER]
DB_PASS=[DATABASE_PASSWORD]
```

> **Note:** Do not commit this file to the repository. It contains sensitive
> credentials and should only exist on the server.

---

## Create the .htaccess File

The application requires a `.htaccess` file in the document root. Create it now:

```bash
sudo nano /var/www/html/.htaccess
```

Add the following content:

```apache
<Files ".env">
    Order allow,deny
    Deny from all
</Files>
```

---

## Restart Apache

Apply all configuration changes:

```bash
sudo systemctl restart apache2
```

---

## Verify the Configuration

Check that Apache starts without errors:

```bash
sudo apache2ctl configtest
```

The output should return `Syntax OK`. If it returns any errors, resolve them
before continuing.

Verify Apache is listening on the correct port:

```bash
sudo ss -tlnp | grep apache2
```

Confirm the custom port appears in the output.

---

## Checklist

Do not proceed to [[Frontend File Deployment]] until every item below is complete.

- [ ] Install Apache2 and confirm it is running with `systemctl status apache2`
- [ ] Update `ports.conf` to listen on `[APACHE_PORT]`
- [ ] Disable the default site and create the application virtual host
- [ ] Create the document root at `/var/www/<project>` with correct ownership
- [ ] Create the `.env` file with all required values filled in
- [ ] Create the `.htaccess` file in the document root
- [ ] Run `sudo apache2ctl configtest` and confirm `Syntax OK`
- [ ] Verify Apache is listening on `[APACHE_PORT]` with `sudo ss -tlnp | grep apache2`