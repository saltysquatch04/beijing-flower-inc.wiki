## Apache2 Web Root Directory Structure

The document root for the cut flowers monitoring service is `/var/www/html/`. This directory contains the web-accessible application files and supporting assets used by the Apache2 service. The Apache2 virtual host is configured to serve `views/loginpage.php` as the application entry point.

```text
/var/www/html/  
├── includes/ # Reusable server-side include files  
├── css/ # Stylesheets  
├── js/ # Client-side JavaScript  
├── flower-images/ # Stored flower images  
├── views/ # Application view/template files  
│ └── loginpage.php # Entry point — served directly by Apache2  
└── logo/ # Logo and branding assets
```

## Directory Details

### `includes/`
Stores reusable server-side files shared across multiple pages. 

### `css/`
Contains the stylesheet files that define the visual layout and formatting of the application interface.

### `js/`
Holds JavaScript files used for front-end behavior such as dynamic UI updates, event handling, and client-side logic.

### `flower-images/`
Stores captured images of the flowers. 

### `views/` 
Contains all rendered page files that make up the application's user-facing interface. Each file in this directory corresponds to a distinct page of the application. `loginpage.php` serves as the entry point and is the first page served by Apache2 upon accessing the application.

### `logo/`
Stores branding assets such as the project logo used by the web interface.

## Notes

- The web root is `/var/www/html/`, which serves as the main public directory for the Apache2-hosted application.
- There is no `index.php` in the root; Apache2 is configured to route directly to `views/loginpage.php` as the entry point.
- Keeping assets separated by type improves maintainability and makes the project easier to navigate.
- Reusable components are placed in `includes/` to reduce duplication across pages.
- Static assets such as stylesheets, scripts, images, and logos are grouped into dedicated directories for organization.
- The `/var/www/html/` web root is not currently managed by a version control system. Files are updated manually by copying new code directly to the server. For update procedures, see the Deployment Plan.