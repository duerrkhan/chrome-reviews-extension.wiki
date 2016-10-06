steps:

1.  user visits a yelp business
    a. obtain biz unique id in background page ( will unique id be useful accross other sites? might need a way to disambiguate)
       found in the edit business link on the business Yelp page
        i. obtained via long/lat of the business, the APIs integrate w/ long/lat lookups
        ii.  use name, city, to pinpoint business on other sites? 
        
2.  user opens our app for reviews form other sites


3.  make API call using biz id to get reviews on other sites
    a. this could be done before the user opens our app via background page if there is too much delay from opening the app to displaying the data 
 
4.  display on our app:
    google places: 4.3  (clickable links to the biz on these sites)
    foursquare:    4.5
    zomato:        8/10
    Some stupid name of our app that gives our awesome metacritic score:  87%
    
5.  Anything else we want to display on the app?
    i. Most mentioned keyword (favorite dish, best hair dresser, etc)
    ii. consolidated picture view so people can see all the dishes 
    


Aggregate steps:  

Get Yelp ID --> Make GET request to Yelp API using biz ID --> Yelp returns JSON w/ everything we need, name/city/addy/phone/long/lat --> 
Use info from JSON to create query to other site's API's (search by name, city, long/lat, etc) -> get info we need from other site's API call 
--> after we make the 3-4 GET requests, parse the data --> display in table on our front end extension page

Using a serverless backend:
   AWS lambda will allow us to make the desired API calls without needing to provision and maintain a server.  All API keys would
   be secured this way.  This will also speed up processing data. Client will only receieve the results from the api call.  
   