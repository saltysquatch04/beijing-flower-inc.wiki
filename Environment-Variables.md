## Environment Variables

The application uses the following environment variables for database connectivity.
For configuration steps, see the Deployment Plan.

| Variable | Description |
|---|---|
| `DB_SERVER` | Hostname or IP address of the database server |
| `DB_USER` | Database username |
| `DB_PASS` | Database password |
| `DB_NAME` | Name of the database |

> **Note:** Variable values are defined in `.env` at the web root and are blocked > from public access via `.htaccess`. Never commit the `.env` file to version control.