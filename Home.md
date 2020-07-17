Project Diary

Project setup and creation based on instruction for a MongoDB, Express, React, Node (MERN) application detailed in the following [Medium Startup Article](https://medium.com/swlh/how-to-create-your-first-mern-mongodb-express-js-react-js-and-node-js-stack-7e8b20463e66).

During setup of the Mongo Database we referred to the [official mongoDB documentation](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/) because we were getting errors at step to execute MongoDB as a service (i.e. $ brew services start mongodb).  We found that we needed to run the command including the version (brew services start mongodb-community@4.2) instead.

Instruction discrepancies:- 1) client/source/index.js import for App was incorrect ( app.js ->. /app/index.js ) 2) Instructions showed a pages.jsx file - code actually needed to be in a n index.js file.
