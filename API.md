# API

The API folder contains code to run specific queries in the database without having to create specific MongoDB queries. These methods are some of the most common queries that a end user would have to run.

## APIFunctions.py
### Get sample tweets by hashtags/mentions/keywords
1. `$match` all instances with the hashtags/mentions/keywords passed in
2. Use `$sample` method to get random samples

### Get trending hashtags/mentions/keywords within X hours
1. `$match` instances within X hours
2. `$unwind` instances by hashtags/mentions/keywords
3. `$group` by hashtags/mentions/keywords and count
4. `$sort` by the counts
5. `$limit` the output to the top few instances

### Get hashtags/mentions/keywords timeline
1. Create timebins
2. `$match` instances in the period you want to look at
3. `$project` to make a new field for each instance that represents the timebin number it should be in
4. `$group` by the timebin number and count
5. Use the counts to plot the timeline

## API.py
Creates a Flask web server, to be able to query the server on using web endpoints
