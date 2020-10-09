Project Diary

Project setup and creation based on instruction for a MongoDB, Express, React, Node (MERN) application detailed in the following [Medium Startup Article](https://medium.com/swlh/how-to-create-your-first-mern-mongodb-express-js-react-js-and-node-js-stack-7e8b20463e66).

During setup of the Mongo Database we referred to the [official mongoDB documentation](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/) because we were getting errors at step to execute MongoDB as a service (i.e. $ brew services start mongodb).  We found that we needed to run the command including the version (brew services start mongodb-community@4.2) instead.

Instruction discrepancies:- 1) client/source/index.js import for App was incorrect ( app.js ->. /app/index.js ) 2) Instructions showed a pages.jsx file - code actually needed to be in a n index.js file.


## Setting up GCP for our project and deploying MoodTracker to the _cloud_
First we initialised gcloud (gcloud init) within our project, this took us to a authentication page for Google Cloud SDK. Once this was accepted, we then went back to our repo and created a app.yaml file. This contains the instructions used by GCP cloud to our app (Getting this to work was trial and error). In the YAML file we pointed our _handlers_ to our client/public/index.html file. After which we deployed this to GCP (gcloud app deploy). This worked, and we could see our html file had been successfully deployed to (http://moodtrackerapp.appspot.com/). Currently, this does not start our application so we cannot interact or see the app. Next episode, we will figure out how to start our front/backend servers and initialise our database. TBC...

We managed to host and run the client by following [this Medium article](https://medium.com/javascript-in-plain-english/quickly-deploy-your-react-app-on-googles-app-engine-6bb97480cc9c), which worked (this time we deployed to [moodtrackerapp](http://moodtrackerapp.com)).  However, this obviously does not talk to the database because we do not have the server running - we think we need to run a backend server inside the gcp bucket that includes a static build of the front end so that they can both run on the same port - but we don't know how to achieve this.  We will probably need to configure the baseURL so that it uses environment variables - we played with changing this from localhost to moodtrackerapp.com but this had no real effect.  We will ask for support from the UI Partner Devs to get this working.

## Hosting our MongoDB
This step was to get our MongoDB hosted so that it can be used with GCP for when we deploy our application. 
We followed the Getting Started tutorial for MongoAtlas on their official website to get it started.
We updated our server/index file to point to our MongoAtlas Cluster hosted database, and it worked a treat. 
**UPDATE** We have lost the database cluster in the ether and cannot access it through out sign in on MongoAtlas, however it still exists sp thats fine. To access this cluster, we used the Mongo shell in the terminal. These commands help navigate:

```
mongo <connection string>
show dbs
show tables
use MoodTracker
db.moods.find()
```
