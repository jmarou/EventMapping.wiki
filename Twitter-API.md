## Twitter API
In order to be able to make API calls to the twitter API you must have a bearer token. 

In this project the API token is saved as environment variable 'TOKEN'. (see: os.getenv('TOKEN')).

See how to inquire twitter API token: [Twitter API v2](https://developer.twitter.com/en/docs/twitter-api/getting-started/getting-access-to-the-twitter-api)

## How to install backend
Backend: [Python](https://www.python.org/), [Flask](https://flask.palletsprojects.com/en/2.0.x/), [PostgreSQL](https://www.postgresql.org/), [PostGIS](https://postgis.net/).
To install cd to flask-server and run (with [pip](https://pip.pypa.io/en/stable/): 

* `pip install -r requirements.txt`


## How to install the Database (PostgreSQL + PostGIS)

1.  `sudo apt update`
2. `sudo apt install postgresql postgresql-contrib`
3. 


## How to install front end
Front end: [React.js](https://reactjs.org/), [Leaflet.js](https://leafletjs.com/).
To install cd to client and run (with [npm](https://www.npmjs.com/)):

* `npm install`

* `npm run build`



Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

