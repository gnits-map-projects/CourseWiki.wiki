This page contains hints on how to do nearby search based on latitude and longitude

## Client

1) Call the web browser API for getting current location
2) Web browser will show a popup asking the user for permission to grab their location
3) Send the lat and long to the backend
4) Backend should return a list of items nearby the provided location

Client can optionally provide a distance/radius.

## Backend - measure distance for each row

Prerequisites:
* Included 2 columns in your table - latitude and longitude
* Populate the columns when you create your items (the client is responsible for provide the items location)

1) Parse the lat and long from the client request
2) Create an SQL query that measures the distance between each item/row in your table and the provided lat and long
3) Exclude rows that fall outside of your radius
4) Sort the results based on distance

Example query:     
https://stackoverflow.com/questions/42917871/how-to-search-nearby-location-with-kilometer-in-mysql

The example above show 2 difference formulas for creating the distance
1) Taking the curvature of the earth sphere into account
2) Simple Pythagorean distance

Option 1 is more accurate and as long as we short distances Options 2 is good enough, the error of margin will be small and users will not notice.

The drawback of this solution is that calculations must be done for each item/row. If you have a to of items there will be performance problems

## Backend - Spatial index

A more efficient solution is to build a spatial index in the database when new items/rows are added.      
Most databased support spatial indexes by adding and configuring plugins, some databases support is out of the box.

There are many different spatial indexes, most common are Kd-tree and R-tree.   
https://en.wikipedia.org/wiki/K-d_tree    
https://en.wikipedia.org/wiki/R-tree

When using a spatial index, your DB query will only calculate the distance on a subset of all rows in the database giving much better performance (this will however requires that your tree is somewhat balanced)

https://dev.mysql.com/doc/refman/5.7/en/creating-spatial-indexes.html
