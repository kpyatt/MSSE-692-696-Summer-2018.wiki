Hello!  My name is Jamie Johnson.  I am currently the Google bike recovery manager / data analyst at the Googleplex in Mountain View, CA.  I spend my days tracking down stray gbikes from all the other tech campuses, private residences, and creeks that the bikes end up at.  I also attempt to discern patterns and trends to make operations more efficient.  I was hired right after the Wall Street Journal published an article about Google not being able to keep track of their bikes.  Our department has come quite a long way in the past six or so months.

My practicum revolves around a data collection and monitoring service.  My husband and I build an aquaponic system in our back yard which uses IBC totes to store fish… which in turn fertilize a small garden.  It’s a closed system and everything that can go wrong seems to find a way to do so.  We set up a series of sensors to monitor various attributes of the system but haven’t yet set up a system to monitor these sensors.  My practicum project will be an automated monitoring service for sets of sensors (grouped into a station setup).  Data visualization and alerts will hopefully be included if I don’t run out of time.   

https://github.com/thegamebabe/AMS
# MSSE 696 Practicum I
### Week 1:
1.	Progress: Read syllabus and posted introduction in Worldclass course shell.  
2.	Problems: I wasn’t able to attend the group meeting.  
3.	Plans for next week: Reach out to Dr Pyatt to figure out what I missed in the group meeting.  Make sure I am up to date with the requirements for the course.
### Week 2:
1.	Progress: Developed proposal for practicum.  Joined Slack group.  Discussed the formation of a channel in Slack for those of us not able to attend the normal weekly meeting.  Brushed off Linux server and brought back into service.
2.	Problems: Had some networking difficulties getting Ubuntu Server on network via wireless connect.  I plan on having a wired connection for the long term.
3.	Plans for next week:   Start working on the annotated bibliography.  Complete database architecture design and implementation.  Set up a meeting with those not able to make the traditional class meeting on Thursdays.  Make sure LAMP server is configured correctly and everything is ready to go for the rest of the course.
### Week 3:
1.	Progress: Set up initial meeting time (and hopefully a weekly meeting time) with group of peers not able to attend the traditional meeting time.  
2.	Problems: Time Commitment Issues kept me from doing as much as I wanted to do this week.
3.	Plans for next week: Continue working on annotated bibliography.  Work on database design.  Study up on RESTful server design.
### Week 4:
1.	Progress:  Met up with alt_time_group aka Grasshopper group. Discussed ongoing planning of our apps.  Continued adding sources to annotated bibliography while doing research on RESTful server design and implementation.
2.	Problems: There is so much to learn and read.  Every subject I read on just opens up more topics to study.  (Good problem to have).
3.	Plans for next week:  Work on my skill presentation.  Figure out what topic I am going to present on. 
### Week 5:
1.	Progress:  Met up with Grasshopper group and Dr Pyatt.  Reading up on organizations I heard about from Dr Pyatt.  Reading up on the concept of dual encryption standards.  Working on skill presentation.
2.	Problems: Always stuggling with how much time I put into reading about how to implement my idea for an application.  I end up going down the rabbit hole.  I am learning a lot but accomplishing little.
3.	Plans for next week: Skill presentation and work on demo for application to share with Grasshopper group.
### Week 6:
1.	Progress:  Met up with Grasshopper group and demoed skills presentations.  Created a bare bones project and database and got the project running.  Can pull data from my database and display.
2.	Problems: I spent all week trying to configure my database into my project and am pretty sure the project is corrupt at this point.  I can not edit any of the java files from within NetBeans without it freezing up my entire system.  I can run the project and mess with the configuration wizards but not any of the java files.  
3.	Plans for next week: I will need to remake my project and reconfigure all the database functionality.
### Week 7:
1.	Progress:  Installed/configured Maven.  Downloaded STS and created a Spring Boot AMS project.  Updated maven dependencies for MySQL database integration and Spring security.  Configured basic security.  Created landing and basic profile pages and controllers. Currently able to display user information once logged in but nothing is stopping someone from accessing a blank profile page.  
2.	Problems: Having issues with Spring Security.  I need to do more research on how to dynamically propogate registered user list from the database.  For now, I disabled the Spring security until I get it figured out.
3.	Plans for next week: Need to figure out my security issue and create an error page so I don't continue getting generic error.  Need to integrate station lists into the profile page as clickable links or as a dropdown list to be selectable.
### Week 8:
1.	Progress:  Updated database to contain stations and stationData. Linked stations and users together in database and project.  Created a stationDataController to go with userDataController.  Profile page now loads a list of all stations belonging to the logged in user but they are not clickable or in a drop down list.  
2.	Problems: Home.html stopped displaying.  Still haven't successfully brought in Spring Security so I am still using my ghetto "temp" security placeholder login screen.  When I move the Controllers into a controller package they aren't found by the application.  I am researching how to fix this.  I don't currently have an index/landing page.
3.	Plans for next week: Create a index/landing page.  Figure out controller and domain package issues.  Create custom error page.  Figure out security configuration issue.  Station list should be interactive.  Possibly work on form validation.
# MSSE 696 Practicum II
### Week 1:
1.	Progress:  Figured out how to add packages to my project (for better organization).  Spent the majority of the week trying to add basic security to the site.  
2.	Problems:  Security Security Security. I can add the security dependencies to the site but only if I hard code the list of users who are able to use the site.  I am working on populating this list from the database but it gets rather complicated pretty quickly.  It appears that many of the demos and tutorials base login by roles which I currently don't have in my application.  I am trying to figure out if there is a reason to add roles to my application or if I should just continue with a single role type.  I am also researching how to dynamically populate drop down menus with information since I am pretty sure I will be doing this a lot in my application.
3.	Plans for next week: Create a index/landing page.  Dynamic form data generation, data validation. Custom error pages (or anything but the Whitelabel error page which I currently have).
### Week 2:
1.	Progress:  Added dynamic dropdown lists which are populated by information from the database.  Researched more about how to add basic security to the site.  Added two custom error pages (and an error controller) and verified that they display under the correct circumstances.  The error pages are very generic and I will add more when I get a feel for what the personality of the page is going to be like.  I have no bells or whistles UI speaking.  Everything is bare at this point.
2.	Problems:  Need to figure out how to grab the choice from the dropdown list and have the controller generate a new page from the choice.  This has ended up being far more difficut than I would have imagined.  Also still working on the security aspect of the site.  I know that this will be a big deal if I ever want to actually use this application in a real world context.
3.	Plans for next week: Create a index/landing page and map in project.  Dropdown menu selection handling, data validation. Continue researching security.
### Week 3:
1.	Progress:  Researched and tried to apply basic security to the site. Had to rollback to previous version of application after it wouldn't work. Got the page mapping working in my project.  The site will redirect to my home page if no page is indicated.  Researched and added basic context testing to the application.  I will need to add a lot more testing after I research how it is automated by Spring Boot.  
2.	Problems:  Security still is one of my biggest problems.  I know I can do this but it is just taking a long time to get it right.  I work on it until I get really frustrated then I move on to other simpler tasks so I feel like I have accomplished something for the week.  
3.	Plans for next week: Dropdown menu selection handling, data validation. Research adding unit testing to project.  Continue researching security.
### Week 4:
1.	Progress:  Researched and tried to apply basic security to the site again. Had to rollback to previous version of application after it wouldn't work again.  Implemented basic logging to see if I could trace through what is going wrong with my security implementations.  I added both a console and rolling file logging system.  I wanted to customize the logging with some color but ran into an issue with my Windows machine.  After much trial and error I included the Jansi dependency in the project and now get customized logging to the console.  I will improve the logging capabilities as I continue in the weeks to come. 
2.	Problems:  For the future I am going to ignore security until I get most of the other things that I want done.  It is taking up the majority of my time each week.  Perhaps after I get the rest of my to-do list done I can spend the rest of the course working on security. 
3.	Plans for next week: Dropdown menu selection handling, data validation. Research adding unit testing to project.  Add more robust logging to project. Create station page and implement station data display.  Work on GUI.
### Week 5:
1.	Progress:  Spent the week working on dropdown menu selection handling.  I would have thought it would be harder to dynamically populate a dropdown menu than to get the selected choice back to my controller... but it wasn't for me.  I added more robust logging to help me track the flow of my program while working on my selection handling problem.
2.	Problems:  I spent four days this week trying to figure out how the pertinent dozen or so lines of code in my project weren't behaving as all the tutorials seemed to show it should. This week was really stressful for me since it really stalled my forward progress with the project.  I needed to be able to select a station from a list to know which station to load.  I stumbled on the solution as more of a matter of luck than skill I'm sorry to say.   
3.	Plans for next week:  I would like to get data validation for the dropdown menus done but I am running out of time and I dont even have the station, sensor, and sensorData pages up and running at this point.  I need to research how Spring MVC and Thymeleaf repositories work with normalization of data in SQL databases to see if I have to tweak my database and domain objects.