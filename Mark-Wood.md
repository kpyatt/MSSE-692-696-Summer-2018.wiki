# Welcome to Mark Wood's page.

For my practicum project, I plan on building an application to learn Korean Sign Language. A cloud architecture
will be used to host the application in Amazon Web Services. This will allow me to focus more on the
development of the application and utilize AWS for the security and configuration of the resources.

# Week 1
## Progress
* Created DeafLabs Architecture Design
* Created AWS Cognito User Pool
* Created S3 Bucket to host static application
* Created Angular application to get a layout designed
* Implemented Cognito authentication for users to login and register
* Started work on Lambda
## Problems
* Running Lambda to http URL (only supports https)
## Plans for next week
* Implement GetKoreanSigns Lambda or design a service to handle the call

# Week 2
## Progress
* Figured out the Lambda issues accessing an external URL using http
* Created GetKoreanSigns Lambda
* Created jest test using lambda-tester to locally test Lambda
* Uploaded ZIP of AWS Lambda to AWS
## Problems
* Developing Angular component for Korean signs
## Plans for next week
* Get the Korean signs component developed

# Week 3
## Progress
* Korean signs component is developed and stubbed out
* Finished testing of the GetKoreanSigns Lambda to pull image and video for the sign
## Problems
* Discovering how to invoke Lambda from S3
## Plans for next week
* Invoke Lambda from S3
* Start work on Translator Lambda

# Week 4
## Progress
* Added AWS Identity Pool for unauthenticated access to run AWS Lambdas
* Added AWS role to invoke lambdas
* Created Lambda client within the frontend to invoke the GetKoreanSigns lambda
## Problems
* Client form is not displaying signs properly
## Plans for next week
* Fix frontend to display signs properly
* Start work on Translator Lambda