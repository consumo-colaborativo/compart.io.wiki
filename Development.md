# Join the team?
* Contact us: hola@compart.io
* See [issue list](https://github.com/consumo-colaborativo/compart.io/issues) 
 
# The application
* **MEAN** stack with [MEAN.js](http://meanjs.org/) boilerplate: [MongoDB](www.mongodb.org), [ExpressJS](http://expressjs.com/), [AngularJS](https://angularjs.org/), [NodeJS](http://nodejs.org/).
* [[Database]] scheme

## Route conventions
_**TODO: Review**_

Convention is as follows:
* Url has the plural like `/messages/`, `/users/`, `/users/:userId/photos`, `/users/:userId/references`
* The id is the singular name followed by `Id` like `userId`, `photoId`, etc
* The route with the id is called nameSingle like `usersSingle`, `compartiosSingle`, etc

Examples
* `/users` route name `users`
* `/users/:username` route name `usersSingle`
* `/users/:username/edit` route name `usersSingleEdit`
* `/users/:username/photos` route name `usersSinglePhotos`
* `/users/:username/photos/edit` route name `usersSinglePhotosEdit`
* `/users/:username/photos/:photoId` route name `usersSinglePhotosSingle`
* `/users/:username/photos/:photoId/edit` route name `usersSinglePhotosSingleEdit`
* `/messages` route name `messages`
* `/messages/:userId` route name `messagesThread` - deviates because it is `userId` not `messageId`
