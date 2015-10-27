#Requirements analysis

##Client's requirements

1. An application that will give to the user the possibility to find his best friendship suggestions into a social network based on his hobbies.  

   **Devs opinion**: The main focus would be to gather as much data as we can about the users from a social network(or a subset of users), then to implement some scoring algorithms so we present the current user the best solutions for friendship.

2. "Well, now everything is into the cloud!"  

   **Devs opinion**: Our client wants us to create a web application that will run into the cloud, in fact this is a good idea, because it ensures us that the app is always available and will be accessible anywhere via a browser.

3. I want my app to be simple to use, so my grandmother would find her tea party friends.  

   **Devs opinion**: The client application would be user friendly, we're thinking that we will have only a few buttons(4-5 buttons). Clicking these buttons would then display enough but not too much info.

4. An important thing is that the app to be available on multiple devices.  

   **Devs opinion**: We will create a REST Api that will be accessible from any type of client. The client that we will build will be a basic web client developed using HTML, a JavaScript Framework and CSS. We will use Bootstrap to ensure that the client app is accessible from multiple devices.

5. I do not want to pay for anything else than developing this app.  

   **Devs opinion**: Every 3rd party that we will use must be free to use.

6. We should present the user interesting suggestions based on his hobbies.   

   **Devs opinion**: After we create a user's profile(containing information about his favourite movies, books, sports and others) we can use different APIs to give him suggestions on what he could read, watch or listen.