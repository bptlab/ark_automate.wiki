# General:
There is a clear seperation of the server side of the application and the client side. Therefore next to the gitignore and the Readme file there are only two folders in the top structure:
* One client folder with its own package.json. There you can find everything regarding the react frontend.
* One server folder with its own package.json. There you can find everything regarding the Node backend and the communication with the database.

## server:
The basic structure is explained [here](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/routes).
The central file here is the server.js. Here all the different routers are being used. 
In the routes folder all the different routers are implemented. For different routes there are different routers. 
Each router forwards the corresponding http request to an appropriate controller by calling a suitable function of the controller. In the controllers the request actually gets handled. While handling the request the functions in controllers use supporting functions from the folder services and data models from the folder models. In the models folder schemas and models are being stored which interact with a database (in our case MongoDB).
The utils folder contains general helper functions.

## client:

The basic structure is explained [here](https://dev.to/pcofilada/simple-react-folder-structure-31lj)