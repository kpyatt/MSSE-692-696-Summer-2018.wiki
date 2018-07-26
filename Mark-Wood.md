# Welcome to Mark Wood's page.

For my practicum project, I plan on building an application to learn Korean Sign Language. A cloud architecture
will be used to host the application in Amazon Web Services. This will allow me to focus more on the
development of the application and utilize AWS for the security and configuration of the resources.

# MSSE 692 - Practicum I
[Week 1](#week-1) &ensp;[Week 3](#week-3) &ensp;[Week 5](#week-5) &ensp;[Week 7](#week-7)<br/>
[Week 2](#week-2) &ensp;[Week 4](#week-4) &ensp;[Week 6](#week-6) &ensp;[Week 8](#week-8)
# MSSE 696 - Practicum II
[Week 9](#week-9) &ensp;&ensp;[Week 11](#week-11) &ensp;[Week 13](#week-13) &ensp;[Week 15](#week-15)<br/>
[Week 10](#week-10) &ensp;[Week 12](#week-12) &ensp;[Week 14](#week-14) &ensp;[Week 16](#week-16)

## Week 1
### Progress
* Created DeafLabs Architecture Design
* Created AWS Cognito User Pool
* Created S3 Bucket to host static application
* Created Angular application to get a layout designed
* Implemented Cognito authentication for users to login and register
* Started work on Lambda
### Problems
* Running Lambda to http URL (only supports https)
### Plans for next week
* Implement GetKoreanSigns Lambda or design a service to handle the call
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 2
### Progress
* Figured out the Lambda issues accessing an external URL using http
* Created GetKoreanSigns Lambda
* Created jest test using lambda-tester to locally test Lambda
* Uploaded ZIP of AWS Lambda to AWS
### Problems
* Developing Angular component for Korean signs
### Plans for next week
* Get the Korean signs component developed
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 3
### Progress
* Korean signs component is developed and stubbed out
* Finished testing of the GetKoreanSigns Lambda to pull image and video for the sign
### Problems
* Discovering how to invoke Lambda from S3
### Plans for next week
* Invoke Lambda from S3
* Start work on Translator Lambda
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 4
### Progress
* Added AWS Identity Pool for unauthenticated access to run AWS Lambdas
* Added AWS role to invoke lambdas
* Created Lambda client within the frontend to invoke the GetKoreanSigns lambda
### Problems
* Client form is not displaying signs properly
### Plans for next week
* Fix frontend to display signs properly
* Start work on Translator Lambda
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 5
### Progress
* Created a AWS Lambda lesson on how to implement lambdas, invoke them, and also interact with Google Translate API
* Updated client frontend form to display signs properly
* Created initial GetTranslator Lambda
* Created a translator component to invoke the GetTranslator Lambda
### Problems
* Issues with the form displaying the returned translation
### Plans for next week
* Fix the display issues with the translations
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 6
### Progress
* Continued work on the frontend invoking the GetTranslator Lambda
* Corrected display issues with the form
* Added unit tests for the frontend and the translation form
### Problems
* Continue to have problems with the async return of translations displaying on the form
### Plans for next week
* Combine the translation and Korean sign output
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 7
### Progress
* Fixed async calls using Promises to handle calls to the Lambda services and then to update the UI forms
* Updated app to Angular 6
* Updated app to a Responsive API using Google Material Design, Angular Material Design and Angular Flex Layout
* Added navbar and updated forms to use Angular Material Icons.
### Problems
* Attempted to create a game component within Angular, but it wouldn't display within UI
### Plans for next week
* Continue game development outside of Angular
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 8
### Progress
* Created sign language game using Phaser.io which is outside of the main Angular application
### Problems
* Game play issues with images and player interaction with game objects
* Incorrect scoring when player interacts, "collides", with images
### Plans for next week
* Fix game play issues
* Fix image sizing and player interaction, "collide", with game objects
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 9
### Progress
* Fixed sign images within game to enhance UI
* Fixed game play issues with player interaction, "collides", with game objects
* Created a second arcade shooter game to give users multiple game choices
### Problems
* Implementing the game within the main app using an Angular component
* Issues with the second game and creating interaction with the shooter and images
### Plans for next week
* Implementing the games within the main app
* Creating service to store sign data in AWS DynamoDB, an Amazon NoSQL cloud database
  * This will provide a better UX by speeding up sign translations and search
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 10
### Progress
* Updated sign model to support signs with multiple images
* Updated UI and Lambdas to support multiple images
* Some progress implementing Phaser.io game within separate Angular module and component
### Problems
* Implementing the game within the main app using an Angular component
* Issues with the second game and creating interaction with the shooter and images
### Plans for next week
* Implementing the games within the main app
* Creating service to store sign data in AWS DynamoDB, an Amazon NoSQL cloud database
  * This will provide better UX by speeding up sign translations and search
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 11
### Progress
* Created AWS DynamoDB NoSQL table to store signs using json
* Created microservices using AWS Lambdas GetSign and PutSign to retrieve and store signs
* Updated Lambda tests using jest for all microservices
### Problems
* Implementing the game within the main app using an Angular component
* Issues with the second game and creating interaction with the shooter and images
### Plans for next week
* Implementing the games within the main app
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 12
### Progress
### Problems
### Plans for next week
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 13
### Progress
### Problems
### Plans for next week
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 14
### Progress
### Problems
### Plans for next week
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 15
### Progress
### Problems
### Plans for next week
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 16
### Progress
### Problems
### Plans for next week
<br/>[back to top](#welcome-to-mark-woods-page)