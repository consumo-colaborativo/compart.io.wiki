# Folder Structure
Next are the main folders and their content explained so every programmer can find out where to locate the files when working on front-end or back-end.

## app/public/
The public folder contains all static content (images, style-sheets, client-side JavaScript).
* ./img/
* ./js/
* ./stylesheets/
* ./vendor/

## app/server/
The server folder is where all the files regarding back-end are located:
* ./model/ contains all your ORM (object-role modeling) models (called Schemas in mongoose).
* ./modules/ contains all javascript functions executed in server.
* ./views/ contains your view-templates (using any templating language supported in express).
* .router.js contains the routes, template rendering and dispatching. 

## config/
The config folder includes all the javascript files defining all the required settings, such as the url for the remote mongo database and so on.

## root
* app.js does all the initialization required by all the controllers, models and middlewares.