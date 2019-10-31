# marvel-api-example
## MEAN stack
The app uses the MEAN stack, so it implements both front and back-end functionalities. 

In the /marvel-angular directory you can find all the code that controls the front-end. This client uses HTTP requests to the Marvel Developers API and sorts them using Angular's routing module.

In the /marvel-server directory you can find the back-end part of the app. It implements a Node.js server using express framework, mongoose and a connection to a MongoDB database, used to store the list of favorite comics that the user can 
create.

## How to run the app
1. First, run the marvel-server with `npm start`, this will start the server, so you can have access to the mongoDB collection.
2. Then you have to run the Angular client using `ng serve --open` this will open the app automatically in your browser
## Functionalities
1. Fetches data  of characters and comics from the Marvel Developers App using HTTP requests
![Comic List](https://github.com/Tamayo312/marvel-api-example/blob/master/mae-foto1.PNG)
2. The user can create a list of comics using the storage of MongoDB
![Comic List](https://github.com/Tamayo312/marvel-api-example/blob/master/mae-foto2.PNG)