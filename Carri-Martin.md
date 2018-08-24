Welcome to my page.

A little about me …

I was born and raised here in Colorado. My recent work experience for the last 10 years has been with a small audio and web conferencing company where I worked first in customer service for a number of years before transitioning to the IT department. In addition to my IT duties there I also took on a Quality Assurance role testing all of our products and developing comprehensive test plans.

For my practicum project I have teamed up with Ben Adams to develop an application that will aid in scheduling scorekeepers for adult recreational softball leagues.

The link to my GitHub repository is https://github.com/Carrichka/Scheduler2

MSSE 692 Practicum I

Week 1 - 
1) Progress: This week I successfully installed Linux on my test machine and started familiarizing myself with the new OS.

2) Problems : Originally, I'd intended to install Linux as a dual boot. I did some research and found a number of tutorials and videos discussing how to accomplish this with Windows 10. However, the machine I am using was running Windows Vista which turned out to be too old to allow for a dual booting option. In the end, I elected to erase the disk and proceed with the installation that way.

3) Plans for next week: My plans for the next week are to develop my project concept and to continue my exploration of Linux.

Week 2 - 
1) Progress: This week I successfully installed Linux server on my test machine and was also able to set it to dual boot with Linux OS.

2) Problems : I found the installation of Linux server very straightforward. The only question I had was how to take a screenshot of the completed installation. In the end, I installed PuTTY on my windows desktop and remotely accessed my server then took the screenshot from there. 

3) Plans for next week: My plans for the next week are to continue fleshing out my project concept and to continue my exploration of Linux.


Week 3 - 
1) Progress: This week I focused on our project. I have teamed up with Ben Adams to develop an application that will aid in scheduling scorekeepers for adult recreational softball leagues. Together, we have put together our project proposal along with our supporting documentation.

2) Problems : I encountered a number of problems trying to figure out how to develop the foundation for our project code. It has been a while since I took the Enterprise Java classes which subsequently makes for a slow start trying to figure out how best to begin. 

3) Plans for next week: My plans for the next week are to continue developing the project by adding database functionality and proper service structure so that we will have a working project to present to the class.


Week 4 - 
1) Progress: This week I ran into several issues attempting to setup database access. While investigating ways around this I managed to continue on with other aspects of the project. Using a stubbed version I was able to get a number of buttons to function so that the add event form may now be accessed. Once the database connection issue has been sorted out it should only be a simple matter of refactoring for DB access.

2) Problems : Unfortunately, I ran into a number of issues that seem to revolve around known bugs in Glassfish 4.1.1 which is the web server that is integrated with NetBeans. I am currently investigating alternate versions or workarounds. In the meantime, I have managed to establish that the code I've written is not at fault. 

3) Plans for next week: My plans for the next week are to continue developing the project's database functionality as well as services for adding an event and adding a new scorekeeper.


Week 5 - 
1) Progress: This week I finally got my JDBC database connection to work within my project. Once I had that my login functionality worked and I was able to move on to implementing my use case for adding new scorekeepers to the database. I created a new service for that and verified that my new entries are in the database. I've also managed to set up and start using my GitHub repo. It now has the latest version of my project which helps my teammates with our collaboration.

2) Problems : The issue I ran into with Glassfish is a known bug that is a few years old. The quickest option for working around it was to modify one of the existing sample connection pools through the admin console to use my database. Once the ping from there successfully reached my database the connection was good. 

3) Plans for next week: My plans for the next week are to continue creating new services and implementing use cases for my project. I plan to continue working on getting dynamic html tables and dropdowns to populate within my JSPs with information from my database tables.


Week 6 - 
1) Progress: This week I made a lot of progress on the functionality of my project. I created dynamic dropdown lists and tables that populate with information from the database. I also implemented functionality to add new events to the database.

2) Problems : The issues I ran into this week revolved around tasks that I had never done before. In order to implement dropdowns and tables dynamically with information from my database I had to first understand how that could be accomplished. 

3) Plans for next week: My plans for the next week are to continue creating new services and implementing use cases for my project. I plan to work on getting my dynamic table listing events for the current week to be adjustable so that other date ranges may also be accessed.


Week 7 - 
1) Progress: This week I continued to implement new functionality for our project. It now has the ability to change the date range displayed in the event list on the home page to show the current week, last week or the week to come. Additionally, I was able to implement the use case for soft deleting scorekeepers from the active dropdown list. 

2) Problems : The only issues I ran into this week revolved around how to get the prepared SQL query statements in my services to provide information from the database that I needed for different date ranges. This exercise helped me to gain a firmer grasp on SQL query syntax as well as experience manipulating prepared statements. 

3) Plans for next week: My plans for the next week are to continue working on the project's UI and become familiar with style formatting using bootstrap. I also plan on wrapping up work on my annotated bibliography.


Week 8 - 
1) Progress: This week I worked with bootstrap for the first time. It was fun playing with all of the user interface design options that it offers. I also wrapped up my annotated bibliography and made sure that it uploaded successfully to my repo. 

2) Problems : I didn't really encounter any problems with the project this week. Instead, I took some time to fix MySQL database issues on my desktop. In this process I found out that simply uninstalling the MySQL application doesn't remove all of the folders. They must be manually deleted from other locations in order to install a fresh copy. 

3) Plans for next week: My plans for the next week are to look into options for creating websockets and/or RESTfull services for our project in the coming weeks of the Practicum II.

MSSE 696 Practicum II

Week 1 - 
1) Progress: This week I researched my options for adding a cloud based component to our project. Among the numerous options available I found an interesting Platform as a Service option from Red Hat called OpenShift. It is a public cloud offering a starter tier for individual experimentation and development. 

2) Problems : I encountered no problems this week as my efforts were focused solely on research. 

3) Plans for next week: My plans for the next week are to look more deeply into OpenShift. I also plan to research RESTful service development and refresh myself on that development process.

Week 2 - 
1) Progress: This week I researched RESTful service development to refresh myself on the process as well as all of the various options. I also met with my teammates Ben and Chad to discuss the application we are going to build in this class. 

2) Problems : I encountered no problems this week with my research efforts.  

3) Plans for next week: My plans for the next week are to continue working with the team to further flesh out our design and functional requirements documentation in preparation for subsequent development.

Week 3 - 
1) Progress: This week I finalized the way I plan to build my RESTful services. I have never before had the opportunity to work with Spring Boot or Maven. In the Enterprise Java class I took on RESTful services what we covered was far more fundamental in order to understand the underlying concepts.

2) Problems : I encountered no problems this week with my research efforts.  

3) Plans for next week: My plans for the next week are to continue working with the team to further flesh out our design and functional requirements documentation in preparation for subsequent development.

Week 4 - 
1) Progress: This week I successfully created a working foundation for my Spring Boot RESTful services. 

2) Problems : Unfortunately this week our team collaboration efforts hit a point of no return that caused one team member to leave the group. From this point on, Ben and I will return to our original team and our original project. I will still be focused on developing RESTful services while Ben develops the front end to consume those services. By going back to our original project we have the benefit of a database design that has already been finalized and tested.  

3) Plans for next week: My plans for the next week are to move forward with my RESTful service implementation efforts. Although I am developing them locally for now, we are still planning to move them to our new Microsoft Azure cloud environment along with our database.

Week 5 - 
1) Progress: This week I began working with our new Microsoft Azure environment. I configured my development environment and laid the foundation for my RESTful services project.

2) Problems : I am currently working out how to establish a database connection between my project and our remotely located database.  

3) Plans for next week: My plans for the next week are to continue with my research into JDBC with Spring Boot.

Week 6 - 
1) Progress: This week Ben and I came to the conclusion that attempting to re-work our original project was not going to be finished in time. Instead, we decided to return to that project and configure it to function in a cloud environment. We were able to successfully set it up on its own machine in the Microsoft Azure cloud and get it to use a remote MySQL database.

2) Problems : There have been a few network related bugs to iron out of the new configuration that we didn't have to deal with when everything was on a local machine. One was an issue where the connection to the database was being closed after about a minute and couldn't be reestablished. I resolved this by manually changing the autoReconnect property of the JDBC connection pool to true so it would automatically reconnect to the database.  

3) Plans for next week: My plans for the next week are to finish implementing our original project use cases and to work with Ben on the front end UI/UX.

Week 7 - 
1) Progress: This week I implemented our last use case to remove an event from the database. I also got started on creating JUnit test cases.

2) Problems : This week I learned how to use radio buttons in a dynamically created table. I'm using radio buttons to select the event I wish to delete and send that information back to my deletion service. This was problematic for me because I had trouble retrieving information from any row other than the first one. Through research, I learned how to uniquely identify the information I needed from the row to send to my deletion service.  

3) Plans for next week: My plans for the next week are to finish up my JUnit test cases and our application documentation.

Week 8 - 
1) Progress: This week Ben and I presented our project, highlighting our accomplishments and challenges during the course of our time in this class. Afterward, I wrapped up the documentation we wished to include for our final project submission including a complete test plan.

2) Problems : I encountered no problems with week creating JUnit and Selenium tests for our test plan.  

3) Plans for next week: Start searching for a job.