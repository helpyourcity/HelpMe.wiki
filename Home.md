# Help Me - a social rescue service
### James, Joshi, Alexis, Ross

## Target audience: 
* millennials to baby boomers
    * LOGIC: Our target audience will consist of users anywhere between the millennial and baby boomer age range.  We are generalizing that all of our users own a smartphone and have a basic knowledge of app usage.  Any users above the baby boomer age range we assume have little to no knowledge of smartphones and/or do not own a smartphone.  These users will likely just use 911 as a rescue service anyway.

## User story:

User opens the app and is brought to a splash page where they will be prompted to create an account (username, password, and address). If the user has already created an account, they will be brought straight to the main page. At the top of the main page there will be a status bar that will contain a warning message if the user is in a danger zone, or a message stating that they’re safe. The middle of the screen will be a live view (google map) of where the user is located as well as the locations of all other users in the vicinity. Users will be color coordinated to display their status; users’ that are blue will indicate that they’re willing to help and users’ that are red will indicate that they need help. 

At the bottom of the screen there will be two buttons; one to logout and one to request for help. When the “request for help” button is clicked a message will relay to all users within the vicinity. If or when another user is willing to respond to the request for help, both parties will be prompted to a chat feature. In the chat feature the helper will see how far he or she is from the person in danger, an option for them to receive direction via text message, how many people or pets are in danger, what equipment is needed if any, basic information of the person in danger (name, number, and address), an option to cancel the help request, and ability to freely communicate with the person in danger. The person in danger will have features such as how far the helper is from them and information of their helper. To prevent users from unnecessarily clicking “request for help” the only way to close a session is if the helper cancels the session reason, or if he or she has been successfully helped. 

Information from chat session will be stored in our database (users information, geolocation, date and time the session was established, and chat information itself).
 


## MVP  
* "request help" button
    * sends location and correlates with nearby helpers
    * info about help requested: number of people, type of crisis
* login/logout
* visual map with directions to helpee
* profiles
* in app messaging or link to start text messaging

## Stretch goals
* landing page
* Facebook/Google/etc login capabilities
* admin
    * see who is helping who
    * visualization of interactions
* AR features
* ADA compliance

## Delegation of Tasks
* James | back end developer
    * server, database
    * Google API 

* Josh | back end developer
    * texting capabilities - elixir + phoenix (?)
    * Creating API - swagger (?)

* Alexis | Front-End/Full stack developer
    * Creating UX/UI
    * React/React native for app 
    * Divide react project into subtasks for team to build components

* Ross | Front-End/Full stack developer
    * Testing engineer
    * React/React native for app
    * Google API/API - swagger (?)

## Tech specs
* react + react native + redux
* PostGIS PostgreSQL 
* Redis
* Elixir + Phoenix
* Landing page - Bootstrap?
* Google Maps API
* AWS: DMS and RDS
* SNS
* Pusher
* Node
    * sockets and socket.io* 
