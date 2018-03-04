The Tweet object is stored in the database as follow:

```
"Tweet": {
   'guid' = (int) Twitter's internal ID for the Tweet,
   'text',
   'author_id',
   'author_name' = (string) The Twitter handle of the author,
   'author_followers_count',
   'timestamp': (time) The time at which the Tweet was made,
   'lon' = (float) The longitude that the Tweet was tagged at,
   'lat' = (float) The latitude that the Tweet was tagged at,
   'words' = (array) An array of words in the tweet, split by spaces,
   'keywords',
   'hashtags' = (array) An array of all hashtags used in the Tweet,
   'mentions_id',
   'mentions_name',
   'urls' = (array) An array of URLs included in the Tweet,
   'favorite_count' = (int) Number of favorites for the Tweet,
   'retweet_count' = (int) Number of times the Tweet was retweeted
}
```