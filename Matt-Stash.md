## **[The Newman Project Repository](https://github.com/MStash/newman)**

# Welcome!
Hey everyone, I'm Matt Stash. I'm based out of Shelton, Connecticut, which is in the south-western area of the state (close to New Haven, the home of the best pizza on Earth. No, NYC pizza is not better. Neither is Chicago. _Trust me_. Also the birthplace of the Hamburger. People dump on Connecticut all the time for how terrible the state is run and how expensive it is to live here (all true!), however there is no denying that as a foodie this is an excellent place to live!). I'm a Software Engineer working mostly on front end development. I'm in the process of leaving my current job as a developer for an equity compensation management company in the area, and starting as a Front End Software Engineer at the Subway World Headquarters in Milford, Connecticut in a few weeks. It's going to be a very interesting transition. I'm going from working on applications that dozens to hundreds of people use daily, to working on applications that get thousands of page hits a second. I'm excited to start thinking about the challenge of developing not just to make it work, but to make it work with _so_ many users daily.

~~My project for the practicum is **[Truckin' Delicious](https://github.com/MStash/TruckinDelicious)**. You can go to my **[repo](https://github.com/MStash/TruckinDelicious)** to read details in the design document, but at a high level this application will be for food trucks (and smaller stand-style businesses) to offer online ordering for their customers. There are other applications like this out there already for larger businesses (restaurants, chains, etc.), however after doing a little research they take a good amount of the profit away from the business for each transaction (Eat24, for example, takes a 12.5% commission per transaction). The goal for the application is for a place that these smaller businesses can advertise and offer online ordering to their customers, at a more reasonable rate. Along with this, I want to build an application that is intuitive to use for the customer, and gives them a pleasant experience through the searching and ordering process.~~

Well, I've run into a bit of an issue with time between the practicum, two new jobs, and a separate project I have been working on for a friend's business. After speaking with Dr Pyatt, I have switched the scope of my project from Truckin' over to this other project I have been working on. I'd rather have full time to work on a single project, rather than splitting my time between two and having questionable quality going into both. Since I have been building this other application out with the technologies I have learned through the time in this class, it made sense to move my full attention over to this other application. 

The application is called **[Newman](https://github.com/MStash/newman)**, and it is an invoicing application for small businesses. Users are able to sign up and add clients to their account, tracking individual work completed for each client and viewing total amounts due. The application is built with React on the front end, and utilizes Firebase as the back end for authentication and data management. Data will be stored in the Firestore NoSQL database. Short term goals for deployment include:
* Authentication
* View Clients
* View Client Details
* Add Client
* Edit Client
* Delete Client
* View Total Due (Client level)
* View Total Due (Account level)

Post deployment there are other required pieces that need to be put into the application in order for me to consider it 'complete':

* Add multiple jobs per client
* Add job details
* Add editor for details to retain formatting
* * Markdown, text editor, etc.
* Print client invoice per job 
* Print client invoice all jobs
* Print account details

***
## **Week 1**
#### **_Progress_**
* I've decided on the stack for my project. The application will be initially built as a web application, responsive for mobile application as well. The goal if I continue this will be to build out a full mobile version of the application, either as a Progressive Web App or in React Native. 
* I was initially planning on building this application using the MERN stack (MongoDB, Express, React, Node), as I wanted to work more with React. However, due to a recent job change I am planning on building this using the MEAN stack (swapping React for Angular). Most of my current experience is with Angular.js (Angular 1), and the company is working with Angular (Angular 2+), so I figure I can use this application to also sharpen my Angular knowledge. I still need to change my design document to reflect this change. 
* Started on the Linux assignments.
#### **_Problems_**
* No real problems this week. I'm happy I was able to settle on my project and stack quickly.
#### **_Plans for next week_**
* Completing the Linux assignments and starting to wireframe out my application.

***
## **Week 2**
#### **_Progress_**
* I've started wire framing out my application. I created a simple mockup of a mobile version of what I am looking to build out, and am in the process of creating more basic wireframes for each page. I've also created a working site map with all the pages I believe I will need to build out, and have a basic idea (so far) of what I am going to need to do for building this out. 
* Completed the Linux assignments. I've used Linux in the past, and am a current Mac user, so I didn't have too much of an issue going through this. The commands are basically the same within OSX (since they are both Unix based, well I think OSX was actually based on BSD, but close enough :) )
#### **_Problems_**
* I ran into a slightly annoying but not project halting issue. Someone has my name! Or rather, _someone also_ has the Truckin' Delicious name. It's a food truck, and not an application, so I don't think there should be any issues moving forward with the name for the time being. 
* I also missed the meeting this week. 3 PM MST is 5 PM where I live, meaning I am either still working or commuting home. We have an alternate group chat going on in Slack for the people that can't make the normal meeting, and we are in process of figuring out an alternate time to meet weekly. 
#### **_Plans for next week_**
* Continue wire framing out my application, plan for the development stages. 

***
## **Week 3**
#### **_Progress_**
* I've been busy wire framing out the application, and almost have all the pages complete (I have quite a few pages, so it is taking some time). 
* I'm also doing quite a bit of research into the MEAN stack, additional tools I'll need for development, and some research into user interface and user experience principles. 
* I'm attempting to pull together my annotated bibliography for this week.
#### **_Problems_**
* One thing I will need to eventually figure out is how to take payments. I'm assuming there is a service I will plug into the application for this, but I will need to research this part of the application out a bit more. 
#### **_Plans for next week_**
* Finalize wire frames
* Finish design document
* Start Development 

***
## **Week 4**
#### **_Progress_**
* Project wire framing complete. I've finalized the pages for my application.
* Project skeleton has been completed and pushed. 
* Bibliography completed.
#### **_Problems_**
* No problems this week except for time :) Between preparing for starting my new job and replacing my now dead car, I've had a hard time finding additional time to work on my project. Things should clear up next week.  
#### **_Plans for next week_**
* Start building out main application pages
* Figure out authentication method I'm using for the site
* Complete seeding database

***
## **Week 5**
#### **_Progress_**
* Framing of most pages complete
* Styling started
#### **_Problems_**
* Time is a continuous issue. I've started a new job, and have a bunch of knowledge I need to catch up on for my new role. Learning all that along with figuring out MEAN is becoming a challenge.  
#### **_Plans for next week_**
* Continue working on page styling
* Start building out logic

***
## **Week 6**
#### **_Progress_**
* Styling mostly complete
* API routes for data storage complete
#### **_Problems_**
* Time again continues to be an issue due to challenges listed in week 5. I have many of the basic of MEAN down, but need to learn many more complex topics in order to get my application built out.  
#### **_Plans for next week_**
* Finish styling
* Finish logic
* Continue figuring out specific knowledge areas I need to focus on for completing my application

***
## **Week 7**
#### **_Progress_**
* I've gone through a mid life crisis on my application development. Due to some time constraints I've been running into issues learning some specific things about my tech stack that I need to successfully build out my application. With that being said, I am going through the process of rolling back what I have done and reworking the application as a React Native mobile application, leveraging Google Firebase for authentication and as a NoSQL database. 
* Aside from being able to move forward a bit quicker due to previous knowledge of this stack, after some soul searching as to the purpose of my application, I came to the conclusion that Truckin Delicious should be a mobile-first application, rather than building out the web component first. Seeing as this is an application for ordering food from food trucks and stands, I see much fewer use from behind a keyboard than I do from a smartphone. This is primarily an application for people on the go, and with smartphones being everywhere, this is a better idea for the long term. 
#### **_Problems_**
* See above. I'm now in a time crunch to get the application beyond where I was when attempting to build this out with the MEAN stack. Since I have built applications before with this stack, I should be able to make good progress. However there are a few new technologies I will need to learn how to use in order to incorporate many of the features I want to add in.  
#### **_Plans for next week_**
* Build out search, results, and shop pages
* Rebuild database in Firebase
* Configure authentication in Firebase
* Integrate Facebook authentication
* Integrate MapViews into results and shop pages

***
## **Week 8**
#### **_Progress_**
* After going back and forth, I've settled on building my project with the MERN stack, replacing Angular with React. Funny enough this was the original stack I wanted to build my project out with, and after going back and forth I realized this is the best decision for me, both for working on this project and advancing my knowledge for my career. 
* Working with Node and MongoDB is also going to be very beneficial for some projects I have coming up, so going with this over Firebase is a much better decision. 
* This week, I got through finishing most of my API for my back end. All routes for Users and Eateries have been completed, and all routes have been tested via Postman to ensure that data is making its way through the API and into the database. 
* Authentication has also been configured and tested. Accounts can be created, logged into, and can access protected routes. I've also added a salt to the passwords to ensure security on credentials. 
* Front end build out has started and is on going.
#### **_Problems_**
* No real challenges this week. After coming to a good place with my choice of technology, I was able to make a lot of good progress through the week. Along with my build, I was also able to learn about a bunch of JS libraries helping in various areas of my application, including password encryption and data validation. 
#### **_Plans for next week_**
* Continue building out the front end
* Make additions to the API as needed

***
## **Week 9**
#### **_Progress_**
* Completed the React components for:
* * Navigation
* * Header
* * Footer
* * Landing Page
#### **_Problems_**
* Time has been a bit of an issue between work, the practicum, and a separate project I have been building for my friend's business.
#### **_Plans for next week_**
* Finish front end components for sign in / sign up / register
* Look into hosting solutions

***
## **Week 10**
#### **_Progress_**
* Completed the React components for:
* * Sign In
* * Sign Up
* * Register
* Settled on Firebase for application hosting. Firebase allows me to host my main application, and deployment is simple. For the database, I will be hosting it on mLab. 
#### **_Problems_**
* Time continues to be my enemy. 
#### **_Plans for next week_**
* Build out components for Eateries, Eatery, Reviews
***
## **Week 11**
#### **_Progress_**
* Completed the React components for:
* * Eateries
* * Eatery
#### **_Problems_**
* Time, time, time. Planning to see about switching the scope of my application.
#### **_Plans for next week_**
* Continue building out front end components
***
## **Week 12**
#### **_Progress_**
* After speaking with Dr Pyatt, I am changing my project focus from Truckin' to the application I have been building for my friend's business. As I have been building this application out simultaneously with Truckin', and using similar technology, it was a bit silly for me to split my time on both applications, when I could instead dedicate more of my time to one application and make it as good as possible.
* The application is called Newman. It is an invoicing application for small businesses. Further details for the app can be found at the top of this wiki, along with the design document included in the repo. 
#### **_Problems_**
* Time is still an issue, and on top of everything else I have picked up a second job as a mentor for Bloc, a remote web development bootcamp. My work for that has not really started up yet, and luckily time for that should be limited until the end of the practicum. 
#### **_Plans for next week_**
* Secure deployment for Newman
* Start planning and building out additional features
***
## **Week 13**
#### **_Progress_**
* Deployed the application to Firebase. Since I am using Firebase for authentication and data storage, this means the entire application is hosted on this service. 
* I have to say, Google has really made the deployment process simple with Firebase. All together took me about 10 minutes to figure out and deploy everything.
#### **_Problems_**
* Much less this week since I am now working on a single application. I definitely was spreading myself too thin previously. 
#### **_Plans for next week_**
* Work on a markdown/text editor solution which text can be stored and retrieved in the stored format
* Brainstorm invoice printing solution
***
## **Week 14**
#### **_Progress_**
* Completed idea for job details
#### **_Problems_**
* Figuring out a good way to store and retrieve data from a textarea while keeping its visual formatting (line breaks specifically)
#### **_Plans for next week_**
* Figure out the above issue
***
## **Week 15**
#### **_Progress_**
* Made some data changes in order to support job details
#### **_Problems_**
* No issues
#### **_Plans for next week_**
* Finish documentation
***
## **Week 16**
#### **_Progress_**
* Finished up last few features to consider v1 ready.
* Completed project presentation & design document
#### **_Problems_**
* No issues
#### **_Plans for next week_**
* Get started on the first of my last two classes!
***
~~## [The Truckin' Delicious Repository](https://github.com/MStash/TruckinDelicious)~~
## **[The Newman Project Repository](https://github.com/MStash/newman)**