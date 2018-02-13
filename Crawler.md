The crawler subfolder contains the code to query the Twitter API, and preprocess data to populate the database. This crawler uses a previous version of the Twitter API, and needs to be updated. 

## download.py
Queries the Twitter API, and creates new Tweet objects to populate the database

## tweet.py
Defines tweet object, so we can pass into the database

## dbco.py
Defining variables for MongoClient and specific collection