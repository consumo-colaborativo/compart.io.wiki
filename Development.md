# Join the team?
* Contact us: hola@compart.io
* See [issue list](https://github.com/consumo-colaborativo/compart.io/issues) 
 
# The application
* **MEAN** stack with [MEAN.js](http://meanjs.org/) boilerplate: [MongoDB](www.mongodb.org), [ExpressJS](http://expressjs.com/), [AngularJS](https://angularjs.org/), [NodeJS](http://nodejs.org/).
* [[Database]] scheme

## Route conventions

Convention is as follows:
* Url has the plural like `/messages/`, `/users/`, `/users/:userId/photos`, `/users/:userId/references`
* The id is the singular name followed by `Id` like `userId`, `photoId`, etc

Examples
* `/user/:username` route name `userProfile`
* `/user/:username/edit` route name `userProfileEdit`
* `/:city/` route name `city`
* `/:city/offers` route name `cityOffers`
* `/:city/requests` route name `cityRequests`
* `/:city/:compartioSlug` route name `compartio`
* `/new/` route name `newCompartio`
* `/about/` route name `about`

