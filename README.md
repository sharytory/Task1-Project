# TASK 1

## Spring Boot
This is a simple Spring Boot app that runs locally and displays a greeting page with a name parameter and an image.

It uses the MVC approach where:
 - **model** is the image
 - **view** is display of html content
 - **controller** is handling http requests

## How to start 
1. Run the **FirstJavaSpringProjectApplication**. This initializes the server. 
2. Now open the http://localhost:8080/greeting url. This sends the request to the **controller** which processes it and makes **Thymeleaf(view)** render the html page.
3. To have your name on the page you need to add a name parameter to your url like this: http://localhost:8080/greeting?name=senya.

This is an example of how this will look:

![Page](screenshots/Screenshot_1.png)