## Background

* By default most browsers only allow web apps to make network requests to the same server it self was downloaded from due to security reasons
* Due to this you may run into problems when making fetch requests from your React app (running on localhost:3000) to the Play backend (running on localhost:9000)
* CORS is a protocol that allows web apps to make requests across different servers
* You need to enable CORS on the backend and it will set a couple of http headers in the response. If those are present the web browser will allow you React App to make the requests
* Detailed explanation can be found here https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS (at least read the initial sections of the article)

## Solution

By default Play does not enable CORS, necessary headers will not be set, and the browser will block the request

You need to enable the CORS filer in Play by adding the following line to `application.conf` file (you only need to add the last line in the text below)

https://www.playframework.com/documentation/2.6.x/CorsFilter

````
# Enabled filters are run automatically against Play.
# CSRFFilter, AllowedHostFilters, and SecurityHeadersFilters are enabled by default.
play.filters.enabled += filters.ExampleFilter
play.filters.enabled += play.filters.cors.CORSFilter
````

Add the line above and restart your server.

From now on the server will set the necessary response headers and the browser will allow your requests.    
You can look at the response headers in Postman to verify that the headers are set.

## Allowed Hosts Filters

Play provides a filter that lets you configure which hosts can access your application. This is useful to prevent cache poisoning attacks.

https://www.playframework.com/documentation/2.6.x/AllowedHostsFilter

````
#play.filters.hosts.allowed = [".example.com", "localhost:9000"]
#Allow all hosts
play.filters.hosts.allowed = ["."]
````