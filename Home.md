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
