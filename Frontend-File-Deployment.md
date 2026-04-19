This page covers copying the application's frontend files from the cloned repository
into the Apache document root.

---

## Copy the Frontend Files

Copy the entire contents of the `frontend/` directory from the repository into `/var/www/html`:

```bash
sudo cp -r /opt/<project>/frontend/* /var/www/html/
```

> **Note:** The trailing `/*` ensures the *contents* of `frontend/` are copied
> directly into `/var/www/html/`, not the `frontend/` folder itself.

---

## Verify the File Structure

Confirm the expected directories and files are in place:

```bash
ls /var/www/html/
```

You should see a `views/` directory among the output. Verify the login page is present:

```bash
ls /var/www/html/views/
```

Confirm `loginpage.php` appears in the output.

---

## Fix Ownership (if needed)

After copying, ensure Apache can read all files:

```bash
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

---

## Restart Apache

```bash
sudo systemctl restart apache2
```

---

## Verify the Application Loads

Open a browser and navigate to:
> **Expected URL:** `http://[VM_HOSTNAME_OR_IP]:[APACHE_PORT]/views/loginpage.php`

> **Note:** The page may display a database connection error at this stage — this is
> expected. MySQL has not been configured yet. The goal here is only to confirm that
> Apache is correctly serving the PHP file and that the redirect from the root URL is
> working. Full functionality will be verified in [[System Integration & Verification]]
> after all components are installed.

If the page returns a **404** or **403** error instead, check the Apache error log
before continuing:

```bash
sudo tail -f /var/log/apache2/<project>_error.log
```

---

## Checklist

Do not proceed to [[MySQL Installation & Database Setup]] until every item below is complete.

- [ ] Copy the contents of `frontend/` into `/var/www/html/`
- [ ] Verify `views/loginpage.php` is present at `/var/www/html/views/loginpage.php`
- [ ] Correct file ownership with `chown` and `chmod`
- [ ] Restart Apache with `sudo systemctl restart apache2`
- [ ] Confirm the page loads in a browser at `http://[VM_HOSTNAME_OR_IP]:[APACHE_PORT]` — a database connection error at this stage is expected and acceptable