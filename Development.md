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

Routes HTML
* `#/` route name `home`
* `#/user/:username` route name `userProfile`
* `#/user/:username/edit` route name `userProfileEdit`
* `#/:city/` route name `city`
* `#/:city/offers` route name `cityOffers`
* `#/:city/requests` route name `cityRequests`
* `#/:city/:compartio` route name `compartio`
* `#/offer_new/` route name `newCompartio` type offer
* `#/request_new/` route name `newCompartio` type request
* `#/about/` route name `about`

Routes JSON
* 'data/cities' Cities list
* 'data/user/:username' User data
* 'data/offers/active/:city/:pageNum' City active offers. :pageNum default 0
* 'data/requests/active/:city/:pageNum' City active requests. :pageNum default 0
