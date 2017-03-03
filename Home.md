#NO ‘ACCESS-CONTROL-ALLOW-ORIGIN’ HEADER IS PRESENT ON THE REQUESTED RESOURCE IN REST JERSEY 1

I got this error while trying to access my application running at port 8080 and front end at 8000.

You may learn more about CORS and same-origin policy here.

Here is the fix for Jersey 1 implementation that I implemented in my application,(Thanks to stackoverflow responses)

    package com.restws.main.config;
    import com.sun.jersey.spi.container.ContainerRequest;
    import com.sun.jersey.spi.container.ContainerResponse;
    import com.sun.jersey.spi.container.ContainerResponseFilter;
    public class CORSFilter implements ContainerResponseFilter {
      @Override
      public ContainerResponse filter(ContainerRequest request, ContainerResponse response) {
        response.getHttpHeaders().add("Access-Control-Allow-Origin", "*");
        response.getHttpHeaders().add("Access-Control-Allow-Headers", "origin, content-type, accept,     authorization");
        response.getHttpHeaders().add("Access-Control-Allow-Credentials", "true");
        response.getHttpHeaders().add("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS, HEAD");
        return response;
      }
    }

Tweak web.xml

    <init-param>
        <param-name>com.sun.jersey.spi.container.ContainerResponseFilters</param-name>
        <param-value>com.restws.main.config.CORSFilter</param-value>
    </init-param>

# FIXING CHROME WILL NOT LOAD LOCAL FILES ISSUE

I was trying to put a couple of js/css/html files together and create an Angularjs application. No points for guessing, it didn’t work.

Long story short, I spent a couple of hours to figure out that the real issue was with the browser.

Chrome will not load local files by default due to security reason, read more about it here.

Solution to this issue is simple though. Follow these steps if you are on Mac (should work for other OS as well),

1. Install local web server (install npm first, if you haven’t already) by using this command on your terminal
    npm install -g -save-dev local-web-server
2. Move to your project folder
       cd <path to your directory> 
3. Run command
    ws
4. Access your application at http://127.0.0.1:8000/index.html

#HOW TO MAKE IMAGES RESPONSIVE IN WORDPRESS
Apart from the standard image size that your theme offers, if you try to customize your image size it might not quite fit the small devices.

If you have any knowledge of php you could tweak the code a little but it would be overridden when you update your theme.

There are few plugins available in the market to address this issue, one I used is 

1. RICG Responsive Images

Install this plugin and all the new images will become responsive by default. 

Only concern here is, this plugin would change newly added images not the existing ones, so for that purpose use the below plugin after adding few additional image sizes in functions.php (If you know to alter php code)

2. Regenerate Thumbnails

Use this plugin to regenerate thumbnails for all the existing images. 