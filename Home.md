Welcome to the Movie-thing wiki!
End goal: A movie suggestion application that suggests movies on user data, or group collected data, that suggests movies through databases such as movielens and imdb, and directs users towards an appropriate streaming service.

Basic functions include:
Recognizing an active host in the server, and suggesting a film based on their preferred genres. This may use a recommendation engine that uses collaborative filtering or content filtering, depending on future scaling.

Basic process map .01 - Movie suggestion through genres, ratings, actors/actresses, directors, producers, etc, through dictionary databases. Returns basic suggestions in terminal. Primarily building dictionaries.

.02 - Basic UI- Integrate a module that would allow a basic UI and for future customization that populates a list of movie suggestions based on filters associated with the dictionary.

.03 - Add in streaming webhooks and place buttons in the UI.

.04 - Allow user account creation, forming a database of user preferences based on a log-on that allows parametric filters to be saved and user preferences to better generate suggestions.

.05 - Allow in application ratings and create a "interested" button for group watching ease of use.

.06 - Quote finder!

.07 - Finding films based on the quality of their catering services 

Known Challenges

Language use (Python, JS, React, C, C#, etc)
UI creation and development
finding a good web scrapper for the databases
Server set up/web hosting
Webhooks for the streaming services or links and how to make sure they dont break constantly
Using a api or similar function to Decider.com