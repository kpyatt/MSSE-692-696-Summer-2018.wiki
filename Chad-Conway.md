My project links:
<br><h3>692 8Wk1 Project</h3>
<a href="https://github.com/agile4java/MSSE692_software_practicum">My eBay Project</a>
<br><h3>696 8Wk2 Project</h3>
<a href="#">Coming Soon:  TrendSpot</a>

<hr> My Annotated Bibliography:
<a href="https://agile4java.github.io/MSSE692_ANNOTATED_BIBLIOGRAPHY/">CONWAY_C_ANNOT_BIBLIO</a>
<hr>
<h1>Practicum Summer 2018 8-week 2</h1>
<div>
    <h2>Week 8 - 3 P's</h2>
    <ul>
        <li>
            <h3>Problems</h3>
            <p></p>
        </li>
        <li>
            <h3>Progress</h3>
            <p></p>
        </li>
        <li>
            <h3>Plans</h3>
            <p></p>
        </li>
    </ul>
</div>
<div>
    <h2>Week 7 - 3 P's</h2>
    <ul>
        <li>
            <h3>Problems</h3>
            <p>
Tried to go with Google Cloud Platform.  However, their idea of a node.js application is something they call functions...serverless.  This would take a complete refactoring of the application.
</p>
        </li>
        <li>
            <h3>Progress</h3>
            <p>Made my first deployment to Heroku of Siteline.  After some additional refactoring I’m able to display the home page.  However, any calls to the server backend cause  Firefox error of ‘Blocked Active Content Request”.  Appears that Heroku hosts my website in https, but I don’t have my server or frontend using SSL.  </p>
        </li>
        <li>
            <h3>Plans</h3>
            <p>Researching different methods of implementing SSL.  I’ve used the built in Angular self-signed certificates and they are junk.  I’m planning to use Let’s Encrypt to get a CA verified Certificate.  Going to try the ACME client first.  If I can’t get that working there’s an npm package called greenlock-express that uses Let’s Encrypt and has a supposedly easy to implement API for express apps.</p>
        </li>
    </ul>
</div>
<div>
    <h2>Week 6 - 3 P's</h2>
    <ul>
        <li>
            <h3>Problems</h3>
            <p>Refactored front-end code to use mongoDB rather than the mySQL database Ben had proposed.  Mongo provides more flexibility going forward, especially considering there may be additional API’s added in the future with an as yet to be determined data object structure.</p>
        </li>
        <li>
            <h3>Progress</h3>
            <p>Integrated with PrimeFacesNG components into the Angular frontend.  Stubbed out the http-proxy structure for node.  Refactored the API’s addresses to the environments folder to facilitate reconfiguring once deployed.</p>
        </li>
        <li>
            <h3>Plans</h3>
            <p>Researching and experimenting with different cloud platform hosting options.  Have registered with Google Cloud Platform, Nodester, Heroku, and Amazon Web Services.</p>
        </li>
    </ul>
</div>
<div>
    <h2>Week 5 - 3 P's</h2>
    <ul>
        <li>
            <h3>Problems</h3>
            <p>This week the ‘worst-case’ scenario played out.  As Ben’s contribution to TrendSpot codebase will be the least of Team Cobra, he offered to create documentation.  This documentation, and the mentality that everything must be specified prior to implementation, has become a complete bottleneck.

Being responsible for the front-end, I offered to create the wireframes.  No sooner had I posted them then Ben started sending messages that he ‘can’t understand what he’s looking at’, and that he ‘will just do the wireframes himself.’  

If I could get Ben to narrow his scope of interest to the database we could make progress.  But he’s insisting on being overly involved in areas that don’t concern him.  He clearly hasn’t spent time studying UX or UI design and is proposing a MS-DOS-like user interface.

I explained that my takeaway from this practicum needs to demonstrate my understanding and ability to design and implement User-Experience-centric design patterns in the front-end.    
</p>
        </li>
        <li>
            <h3>Progress</h3>
            <p>I have the API calls to Walmart’s Open API, eBay’s Most Watched API, and Google Trends completed in the backend.  I have the Angular front-end UI complete, using widgets from Prime Faces.  Next, I will implement the frontend services that call the backend API calls.</p>
        </li>
        <li>
            <h3>Plans</h3>
            <p>Thursday night Ben called an impromptu meeting.  It was my mom’s birthday and we were having a family celebration so I wasn’t able to attend on short notice.  Afterwards, Ben sent me messages saying ‘he is concerned about my level of commitment to the project.’  And that ‘I need to commit meeting with the group.’  

At this point I’ve decided to complete this project solo.  Our group has been bogged down in design and documentation for weeks.  This has been a valuable lesson in how the Waterfall Method causes stalled projects and little results.</p>
        </li>
    </ul>
</div>
<div>
    <h2>Week 4 - 3 P's</h2>
    <ul>
        <li>
            <h3>Problems</h3>
            <p>I have been researching API’s for our project.  It’s called TrendSpot.  The goal is to bring together research API’s and analaysis API’s to allow an online retailer to flush out trends in online consumerism.

The problem is that most of the API’s are either private, for partners, or are extremely expensive.  It appears data is not considered an open and accessible common good.  Data As A Service has a steep price tag.</p>
        </li>
        <li>
            <h3>Progress</h3>
            <p>The API’s we have decided to include in the first iteration of TrendSpot are:

WalmartOpenAPI – Here we can find products that are currently trending on Walmart.com
GoogleTrends – This is a pseudo API but it’s a good historical trend spotter because they have data going back to 2004 based on Google search keyword popularity.</p>
        </li>
        <li>
            <h3>Plans</h3>
            <p>This week Team Cobra met again.  We detailed which calls to Walmart’s API we will be implementing and discussed the data objects to store in the database.  I’m getting a bad feeling here.  Ben seems to be taking the waterfall approach to this project, and we don’t have the time to commit to that, besides it’s outdated and risky.

I suggested we take a black box approach, each of us is a block box, and we simply specify the inputs and outputs we will accept and output.  We will see, but this doesn’t seem to be headed in an Agile direction.</p>
        </li>
    </ul>
</div>
<div>
    <h2>Week 3 - 3 P's</h2>
    <ul>
        <li>
            <h3>Problems</h3>
            <p>The eBay Development Team has begun implementing new API’s for integration with image searching, AI, and Machine Learning.  In the process they have broken several components of the current API offerings.  Namely, the Merchandising API, which constitutes a significant portion of the calls my application makes to eBay.

There are other API’s with the functionality I’m looking for, however, this will require a complete rewrite of my Authentication flow as the alternate API’s use O’Auth 2.0 and the Merchandising API used what eBay termed Auth n’ Auth.
</p>
        </li>
        <li>
            <h3>Progress</h3>
            <p>I talked with Ben Adams and Carri about collaborating on a project together.  It appears that we would form a complementary team; my area of focus being full-stack leaning towards front-end, Carri is Java focused, and Ben can develop the database.

I feel Ben’s eagerness to collaborate is a thinly veiled last ditch effort to get through the Software Engineering Practicum.  He states repeatedly that he is a database guy which leaves me wondering why he is in the Software Engineering Practicum.  

I am also hesitant about taking on a team project for a 2-month sprint.  The only feasible, reasonable approach will be to approach the project with an Agile perspective.  Rather than create full UML documentation and spec out every component, class, object and variable, I would like to see us implement the project feature-by-feature.  Then, at Week 7, we can complete whatever feature we’re currently on and focus on testing and deployment.</p>
        </li>
        <li>
            <h3>Plans</h3>
            <p>I am spending this week in intensive brainstorming idea incubation.  I feel any useful application developed around eBay will have far too wide a scope.  I would still like to come up with a small application that can somehow benefit the online retailing person.</p>
        </li>
    </ul>
</div>
<div>
    <h2>Week 2 - 3 P's</h2>
    <ul>
        <li>
            <h3>Problems</h3>
            <p>
                After talking with Jamie, the end-user for my eBay application, I've realized there is little benefit or value in simply
                "cloning" the eBay UI functionality in my own app. She is comfortable with the eBay site, it works for her
                needs, and implementing all the functionality she currently has would take a development team years, as it
                has the eBay dev team.
            </p>
        </li>
        <li>
            <h3>Progress</h3>
            <p>
                After spending some time talking with Jamie, I have found a "need" in her online retailing workflow that would bring her
                value and potentially increase her profitability and grow her business. As on online-reseller, spotting consumer
                preferences and products that are currently selling, is a continuous challenge and time-intensive task. In
                addition, making a profit and not ending up with unsold inventory is a vital aspect of running a successful
                online business.
            </p>
        </li>
        <li>
            <h3>Plans</h3>
            <p>
                Had a teamcobra meeting this week and Ben and Carri are onboard for designing and building an app concept I'm calling TrendSpot.
                Researching online APIs, Open databases, and ecommerce sites, I've found that there are resources programmitically
                available that can help provide insight and data into what products are selling and trending. TrendSpot is
                intended to bring these resources together and provide the user an accessible way to search and gather information
                from these resources.
            </p>
        </li>
    </ul>
</div>
<div>
    <h2>Week 1 - 3 P's</h2>
    <ul>
        <li>
            <h3>Problems</h3>
            <p>
                Migrated to an Ubuntu-only development environment. Some difficulty configuring the development environment. Specifically,
                while I created my development folders in the correct location, where node.js was installed was a directory
                under root ownership. Rather than have to use "sudo" each time a package was installed, I was able to reassign
                permissions for the folder where nodejs is installed.
            </p>
            <p>
                Dual-install on new laptop went smoothly. I spent a lot of time however, backing up the old laptop to an external hdd. Bringing
                those files into the Windows partition of my dual-boot dev laptop worked relatively well, but some files
                and dependencies broke when brought into the ubuntu half.
            </p>
            <p></p>
        </li>
        <li>
            <h3>Progress</h3>
            <p>
                Rather than have to use "sudo" each time a package was installed, I was able to reassign permissions for the folder where
                nodejs is installed.
            </p>
            <p>
                After struggling with backing up project files, copying them to the windows partition on my dual boot development laptop,
                then mounting that drive in ubuntu and importing them, I realized I could simply push what I needed to my
                github account and then clone the repositories down to my ubuntu OS.
            </p>
        </li>
        <li>
            <h3>Plans</h3>
            <p>
                Meeting with Ben and Carri, the other members of my teamcobra. We're planning to collaborate on a single project, at this
                point we're planning to use my eBay online retail project from the first 8 weeks.
            </p>
        </li>
    </ul>
</div>