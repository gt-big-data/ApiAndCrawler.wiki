The Tweet object is stored in the database as follow:

```javascript
'Tweet': {
   'guid',
   'text',
   'author_id',
   'author_name': The Twitter handle of the author,
   'author_followers_count',
   'timestamp': The time at which the Tweet was made,
   'lon': The longitude that the Tweet was tagged at,
   'lat': The latitude that the Tweet was tagged at,
   'words': An array of words in the tweet, split by spaces,
   'keywords',
   'hashtags': An array of all hashtags used in the Tweet,
   'mentions_id',
   'mentions_name',
   'urls': An array of URLs included in the Tweet,
   'favorite_count': Number of favorites for the Tweet,
   'retweet_count': Number of times the Tweet was retweeted
}
```