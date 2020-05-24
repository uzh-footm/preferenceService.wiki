Welcome to the preferenceService wiki!
### Description of the service
This microservice is used to provide a very important feature to the application. This microservice gives the functionality to the user to create his or her own preferred team. In order to create a team, user needs first to choose the lineup formation of the team. The system has already built in lineup team formations that the user needs to choose first. After choosing the formation, user will select a player for each position in order to create his own preferred team.

### Swagger API documentation
In the picture below can be found all of the REST endpoint of the application. For further information about the response and requests please look at the swagger API documentation on this link: 

https://app.swaggerhub.com/apis/lazemi9/preferenceService/1.0.0

![ Swagger api ](https://i.imgur.com/fOXmQMH.png)

### Use cases

Here we are going to present in more detail all of the use cases that this microservice offers:

#### Create a Team - this is the use case where the user creates a team 

#### Delete a Team - this is the use case where the user deletes an existing team.

#### Update Team name - this is the use case where the user changes the name of the team.

#### Update Team formation- this is the use case where the user changes the formation of the team.

#### Update Player position - this is the use case where the user changes the position of the player in the team.

#### Select a Team - this is the use case where the user selects a team which is already created.

### Testing of the microservice
In order to ensure that we have a fully working web application we have tested each part of the application using dropwizard-testing module to test resource classes, representation classes, serialization, deserialization, client implementation.

### CI 

Travis CI is used for continuous integration, it does the following jobs. 
- Building 
- Testing 
- Pushing the docker image to docker registry (docker image is built using the maven-Spotify plugin)
- Pushing the Javadoc to Github pages ( https://uzh-footm.github.io/preferenceService/ )
- Pushing the code or analysis to sonarCloud 
- Integrated with coveralls 
