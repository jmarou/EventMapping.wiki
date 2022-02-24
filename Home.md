# Welcome to the EventMapping wiki!

Technologies used for this application: 

![Python](https://img.shields.io/badge/Python-%23323330?style=flat&logo=python&logoColor=%155509708) ![Flask](https://img.shields.io/badge/flask-%23323330.svg?style=flat&logo=Flask&logoColor=white) ![Postgres](https://img.shields.io/badge/PostgreSQL-%23323330.svg?style=flat&logo=postgresql&logoColor=%23316192) 
![HTML5](https://img.shields.io/badge/html5-%23323330.svg?style=flat&logo=HTML5&logoColor=23E34F26) ![CSS3](https://img.shields.io/badge/CSS3-%23323330.svg?style=flat&logo=css3&logoColor=%231572B6) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=flat&logo=Javascript&logoColor=%23F7DF1E) ![Leaflet](https://img.shields.io/badge/Leaflet.js-%23323330.svg?style=flat&logo=leaflet&logoColor=199900) ![React](https://img.shields.io/badge/React.js-%23323330.svg?style=flat&logo=react&logoColor=23E34F26) 

Front end: [React.js](https://reactjs.org/), [Leaflet.js](https://leafletjs.com/).
To install cd to client and run (with [npm](https://www.npmjs.com/)):

* `npm install`

* `npm run build`


Backend: [Python](https://www.python.org/), [Flask](https://flask.palletsprojects.com/en/2.0.x/), [PostgreSQL](https://www.postgresql.org/), [PostGIS](https://postgis.net/).
To install cd to flask-server and run (with [pip](https://pip.pypa.io/en/stable/): 

* `pip install -r requirements.txt`

In order to be able to make API calls to the twitter API you must have a bearer token. 

See how to inquire twitter API token: [Twitter API v2](https://developer.twitter.com/en/docs/twitter-api/getting-started/getting-access-to-the-twitter-api)

In this project the API token is saved as environment variable 'TOKEN'. (see: os.getenv('TOKEN')).

Inside the flask-server folder run the following commands:
- pip install -r requirements.txt
- python3 server.py




Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

