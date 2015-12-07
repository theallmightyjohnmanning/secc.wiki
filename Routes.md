### Summary
In a PHP MVC, you expect to be able to use a human readable url instead of native PHP GET variables to access content. Instead of `http://yourwebiste.com/profile?user=username`, it is much more intuitive to have the structure be like `http://yourwebiste.com/profile/John`. SECC routes have a number of options that can be used to accomplish different things, and are organized in a maintainable fashion.

### Creating A Route  
The recommended way to create a route is to use the LACE interface. Use the command `route make:name` and this will drop you into a new LACE level. Here you will be asked a series of questions to configure your new route.   

**1:)** _Enter the name of the path that you wish to give this route._  
**2:)** _Enter the name of the controller that you wish to give this route._  
**3:)** _Enter the name of the method that you wish to give this route._

Let's say you enter the following as your answers.  

**1:)** about  
**2:)** PageController  
**3:)** about  

This will generate a new route in the `app/routes` directory named `about.json`. That file will look like the following.  

    {   
        "name": "about",  
        "path": "about",  
        "controller": "PageController",  
        "method": "about"  
    }  

Your route will also be added to the routes container in `app/containers/routes.json`. You can alternatively create the route json file and add it to the container manually, but using LACE is faster.  

### Basic Route
These are json key/value pairs pointing to specific attributes of the route.  
`name` - _The pointer to this route_  
`path` - _The url of the route [http://yourwebsite/path]_  
`controller` - _The data controller class that this route points to_  
`method` - _The method of the route's controller that this route calls_  

### Route With URL Paramaters
Your route's path can also have parameters. Let's say you have a profile route like the original example. You can pass the username into your route's method by adding a variable to the path. This is the same as native PHP and the GET variables passed like `http://yourwebsite.com/profile?user=username`, only it has a more user friendly architecture. So if you wanted a url like the one described your route file would look like this...   

    {   
        "name": "profile-user",  
        "path": "profile/{username}",  
        "controller": "ProfileController",  
        "method": "profile"  
    }  

Your route's method would then have to accept a parameter when it's called. So if you wanted to access a user's profile using this route you would setup your method like the following...  

    public function profile($username)
    {
        // Use the $username variable passed in through the url.
    }  

### Deleting A Route
If you need to delete a route, the recommended way to do so is using the LACE interface. Use the command `route delete:name`, this will delete the route's json file from the `app/routes` directory as well as remove it's key from the `app/containers/routes.json` file. You will of course need to clean up any views or controllers that are using this route manually however.