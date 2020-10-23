Welcome to the Twitter-Analysis wiki!

# INTRODUCTION
The exponential increase in the number of Internet users and social media platforms and the consequent increase in velocity and size of the data generated have showcased    the shortcomings of traditional database management. The difficulty in managing very large amounts of data in a distributed database, a rigid relational schema, the lack of conformance of data to a structured format propelled the developer community to create a new kind of data store alternative to the traditional relational stores.
Text-based documents contain lots of information. Examples include books, legal documents, social media, and e-mail. Extracting information from text-based documents is critically important to modern AI systems, for example in search engines, legal AI, and automated news services. Extraction of useful features from text is a difficult problem. Text is not numerical in nature; therefore a model must be used to create features that can be used with data mining algorithms. The good news is that there are some simple models that do a great job at this, including the bag-of-words model that we will use in this chapter. Our project is cover extracting features from text for use in data mining applications.

# Loading data in to Data Frames with Authorization Keys

`consumer_key = secrets['consumer_key']`

`consumer_secret = secrets['consumer_secret']`

`access_token = secrets['access_token']`

`access_token_secret = secrets['access_token_secret']`

`auth = tweepy.OAuthHandler(consumer_key, consumer_secret)`

`auth.set_access_token(access_token, access_token_secret)`


We are going to get our tweets from Twitter’s search function. We will create a reader that connects to twitter using our authorization, and then use that reader to perform searches. In the Notebook, we set the filename where the tweets will be stored:

`import os`

`output_filename = os.path.join(os.path.expanduser("~"),   "Data", "twitter", "python_tweets.json")`

## Saving tweets
`import json`

Next, create an object that can read from Twitter. We create this object with our authorization object that we set up earlier:

`t = twitter.Twitter(auth=authorization)`

Creates a blank line under the tweet so that we can easily distinguish where one tweet starts and ends in our file:

`with open(output_filename, 'a') as output_file:`

   `search_results = t.search.tweets(q="python", count=100)['statuses']`

   `for tweet in search_results:`

       if 'text' in tweet:

           output_file.write(json.dumps(tweet))

           output_file.write("nn")


def get_all_tweets(screen_name):

	# initialize a list to hold all the tweepy Tweets
	alltweets = []	
	
	# make initial request for most recent tweets (200 is the maximum allowed count)
	new_tweets = api.user_timeline(screen_name = screen_name,count=200)
	
	# save most recent tweets
	alltweets.extend(new_tweets)
	
	# save the id of the oldest tweet less one
	oldest = alltweets[-1].id - 1
	
	# keep grabbing tweets until there are no tweets left to grab
	while len(new_tweets) > 0:
		print("getting tweets before %s" % (oldest))
		
		# all subsiquent requests use the max_id param to prevent duplicates
		new_tweets = api.user_timeline(screen_name = screen_name,count=200,max_id=oldest)
		
		# save most recent tweets
		alltweets.extend(new_tweets)
		
		# update the id of the oldest tweet less one
		oldest = alltweets[-1].id - 1
		
		print("...%s tweets downloaded so far" % (len(alltweets)))
	
	# transform the tweepy tweets into a 2D array that will populate the csv	
	outtweets = [[tweet.id_str, tweet.created_at, tweet.text, tweet.favorite_count, 
	              tweet.in_reply_to_screen_name, tweet.retweeted] for tweet in alltweets]
	
	# write the csv	
	with open(path + '%s_tweets.csv' % screen_name, 'w') as f:
		writer = csv.writer(f)
		writer.writerow(["id","created_at","text","likes","in reply to","retweeted"])
		writer.writerows(outtweets)
	
	pass


`# Find and print the top 10 tweets by number of likes`

`top10 = tweets.sort_values('likes',ascending=False)`

`top10 = top10.reset_index(drop=True)`

`top10 = top10.head(10)`

`for i in range(len(top10)):`

  `print("{}) At {} likes:".format(i+1, top10.likes[i]))`

  `print(top10.text[i]+"\n")`


