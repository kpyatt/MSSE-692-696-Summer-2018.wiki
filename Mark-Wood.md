# Welcome to Mark Wood's page.

For my practicum project, I plan on building an application to learn Korean Sign Language. A cloud architecture
will be used to host the application in Amazon Web Services. This will allow me to focus more on the
development of the application and utilize AWS for the security and configuration of the resources.

**Signing Fun Application** - http://cognitosample-deaflabs.s3-website-us-east-1.amazonaws.com<br/><br/>
[Annotated Bibliography - MSSE 692 and MSSE 696](#annotated-bibliography---msse-692-and-msse-696)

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
* Finally able to display games using Angular components within the main application
* Trying to use DummyComponent and nav links to resolve issue of reloading games
### Problems
* Continue to have issues reloading game from navigation links (tried using routerLink and DummyComponent to route)
* Issues with the second game and creating interaction with the shooter and images
### Plans for next week
* Fix issues with reloading the game component
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 13
### Progress
* Create a game Angular component that creates a Phaser.GAME configured with Scenes (Phaser3 uses Scenes not States)
* Created Scene class for "preloader" to load images, sprites, music and display a "loading" progress bar
* Created Scene class for "mainmenu" to display game choices for multiple game options (arcade or space shooter game)
### Problems
* Issues navigating between scenes to display the game
* Resizing issues for mobile devices
* Player movement issues for mobile devices
### Plans for next week
* Fix scene navigation issues
* Fix player movement issues on mobile devices
* Fix resizing issues on mobile devices
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 14
### Progress
* Created Scene class "game" for the arcade sign game
* Added separate route for games to separate them from the home components and also so logins are not required
* Updated images, fonts and music for arcade game
* Added buttons for Main menu game choices
* Updated Scene classes for preloader, mainmenu and game to fix navigation issues
* Added event listener for "deviceorientation" to support player movement on mobile devices
* Added event listener for "resize" issues on mobile devices and smaller screens
### Problems
* Continue to have some player movement issues on mobile devices
* Resizing is still an issue on some devices
### Plans for next week
* Try to resolve remaining player movement and resizing issues on mobile devices
* Retrieve signs for the games via the existing service call to the GetSign AWS Lambda (retrieves signs from DynamoDB)
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 15
### Progress
* Updated deviceorientation method to handle player better player movement
* Added check for mobile device (if mobile, use deviceorientation, if not, use cursor keys for player movement)
* Added check to pause the game if mobile device is in portrait mode since the games fit better in landscape mode (this may be removed once resizing issues are resolved)
### Problems
* Some player movement issues still remain on mobile devices
* Resizing is still an issue on some devices
### Plans for next week
* Resolve remaining player movement and resizing issues on mobile devices
* Retrieve signs for the games via the existing service call to the GetSign AWS Lambda (retrieves signs from DynamoDB)
* Implement Sign Defender game
<br/>[back to top](#welcome-to-mark-woods-page)

## Week 16
### Progress
* Updated game component resize method to use window and game height to width ratio to handle resizing issues
* Started implementation of the Sign Defender game
* Started retrieval of signs via service calls to the AWS Lambda microservice GetSign
### Future Progress
* Continue development to fix any issues with resizing and mobile devices
* Continue development to add the Sign Defender game
* Continue extending the game by adding more sign language support like American Sign Language
* Continue extending the game by improving game play
* Continue the development of a progressive app which will allow sign learning and game play to run offline by using local storage
<br/>[back to top](#welcome-to-mark-woods-page)

## Annotated Bibliography - MSSE 692 and MSSE 696
### Amazon Web Services. 
Amazon. (n.d.). What is Amazon cognito? Retrieved from https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html 
This article discusses what Amazon Cognito is and how it’s used for authentication, authorization, and user management for web and mobile apps. It also discusses the main components of Amazon Cognito which are user pools and identity pools. This is a great starting article to learn about Amazon Cognito and to setup user access to your site as well as granting users or apps access to other AWS services. It also has links to many other articles to get more in-depth detail of all the aspects of Amazon Cognito. 

Amazon. (n.d.). What is AWS Cloud9? Retrieved from https://docs.aws.amazon.com/cloud9/latest/user-guide/welcome.html 
This article discusses what the AWS Cloud9 IDE service is and how to use it. It covers how to code, build, run, test, debug, and release software in the cloud. This is a must read for developers wishing to develop code in a browser environment with easy setup, easy access to your code, and easy testing and access to AWS services for your code. It is also great if you want a private repository instead of using GitHub; however, there is a fee associated with this if you have multiple users. 

Amazon. (2015). What is AWS CodePipeline? Retrieved from https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html 
This article discusses what AWS CodePipeline is and how to integrate it with your code. It covers the continuous delivery service and how you can use it to model, visualize, and automate the steps required to release software. It is a great read for any developer wishing to provide continuous delivery of their software after building and testing their code. 

Amazon. (n.d.). Installing the AWS command line interface. Retrieved from https://docs.aws.amazon.com/cli/latest/userguide/installing.html 
This article discusses the installation of the AWS CLI on Linux, Windows, and macOS using the pip python package manager. It also covers standalone installers using bundled installers. This is a great article for anyone wishing to build code on their own machine. If using Cloud9, the AWS SDK should already be installed. 

Amazon. (n.d.). What is AWS Lambda? Retrieved from https://docs.aws.amazon.com/lambda/latest/dg/welcome.html 
This article discusses the serverless architecture AWS Lambda and how to run services without provisioning or managing servers. It explains the benefits of lambdas and why you should use them as well as the supported languages. This is a great article for developers wishing to implement microservices and allow Amazon to handle provisioning, scaling and security issues. 

Amazon. (2014). Setting up for amazon RDS. Retrieved from https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_SettingUp.html 
This article discusses how to set up Amazon Relational Database Service (Amazon RDS). It covers signing up for AWS, creating an IAM User, determining requirements, and providing access to your DB instance within your VPC by creating a security group. This is a great article for anyone trying to setup RDS. 

Amazon. (2014). Creating a PostgreSQL db instance and connecting to a database on a PostgreSQL db instance. Retrieved from https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.PostgreSQL.html 
This article covers creating a PostgreSQL database (DB) instance within Amazon, running the DB instance class, and automated backups. It also covers connecting to the DB instance using pgadmin and deleting the DB instance. This is a great read for anyone wishing to setup a PostgreSQL relational database (RDS). 

### Phaser.io Games Using Phaser 3 
Davey, R. (2018). Getting started with phaser 3. Retrieved from http://phaser.io/tutorials/getting-started-phaser3 
This article discusses the requirements for developing games using HTML5 and JavaScript. It comprises multiple articles discussing setup steps including understanding why a web server is necessary to serve the games over the HTTP protocol for security reasons, code editors, an example and more resources. This is a great resource for beginners of Phaser.io and HTML5 games using either WebGL or Canvas to draw the games. 

Davey, R. (2018). Making your first phaser 3 game. Retrieved from http://phaser.io/tutorials/making-your-first-phaser-3-game 
This article walks you through building your first Phaser 3 game. It covers loading assets, world building, platforms, player, physics, keyboard, collision, scoring and gravity. This is an awesome set of articles to build your first game and understand the Phaser HTML5 framework! Once you have this knowledge, you will feel more comfortable tweaking the game and making it your own. 

Davey, R. (2018). Phaser 3 API documentation. Retrieved from https://photonstorm.github.io/phaser3-docs/index.html 
This is currently a GitHub repository, but it is the documentation for the Phaser 3 API. Currently, only the Phaser 2 API documentation is hosted on the phaser.io site; thus, this repository is needed if building newer games using Phaser 3 which was released in 2018 and not Phaser 2. Great documentation to understand the new API since Phaser 2 and Phaser 3 are very different when getting into the nuts and bolts of loading assets, platforms, interaction, etc. 

Phaser. (2018). Phaser 3 examples. Retrieved from http://labs.phaser.io/ 
This is a great website to peruse running Phaser 3 examples online. Numerous examples are included which include actions, animations, audio, textures, and many more. Even better, you can edit the code for each game you’re browsing using their online sandbox! Tremendous resource of Phaser 3 games and the sandbox is an excellent way to quickly play and test code. 

Phaser. (2018). Community phaser tutorials. Retrieved from http://phaser.io/learn/community-tutorials 
Phaser’s community site hosting tutorials on how to design and run Phaser games. The community tutorial site, unlike the official site, has more Phaser 3 tutorials as well as newer ones. It covers a variety of games including modular games, tilemaps, intergration of Facebook Instant Games API, converting Flash games to Phaser, and many more. 

Phaser. (2018). Official phaser tutorials. Retrieved from http://phaser.io/learn/official-tutorials 
Phaser’s official site hosting tutorials on how to design and run Phaser games. Currently, it is a lot of Phaser 2 tutorials, but it still helps to learn the framework and make small tweaks to the code if running under Phaser 3. It covers a variety of games including game analytics, advanced rendering, motion paths, shoot-em up games, and many more. 

Photonstorm. (2018). Phaser 3 GitHub repository of examples. Retrieved from https://github.com/photonstorm/phaser3-examples 
This is a great GitHub repository of Phaser 3 games. The code can be downloaded and individual games can be run to learn how each game works. It also explains that you need a web server to run the examples and shows how to setup a Node.js server. It is a must download and code read if you want to understand and see how different games like arcade or space games work. 

<br/>[back to top](#welcome-to-mark-woods-page)