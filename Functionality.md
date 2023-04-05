## Query 1
### Location: archive-member.php
### Description: 
Post type “question” is used to answer all of the frequently asked questions of the users on the website. Figure 1 shows how the code queries all the posts from post type “question” and displays the title of the frequently asked question of each post as a button. When the button is pressed the content/answers to the frequently asked questions are displayed right beneath each title.

<img width="365" alt="figure-1" src="https://user-images.githubusercontent.com/61286557/229972682-d8da1686-b81f-4cb0-8f47-296a8870e9fa.PNG">
Figure 1





## Query 2
### Location: single-service.php
### Description: 
Post type “member” is used to list all the members that are related to a specific service. These are the members that can be consulted for assistance on that particular service. Members are listed in ascending order based on the job position that they have. A portrait thumbnail with the same dimensions are used for each member with a clickable link of their names. The link would take the user to the member’s own page for further consultation. 
 
<img width="438" alt="figure-2" src="https://user-images.githubusercontent.com/61286557/229973073-74c90a70-2715-474f-8f59-b414821460b2.PNG">
Figure 2




## Query 3
### Location: single-member.php
### Description: 
The get_field() function returns all of the services associated with a particular member. If related services are found, the service title and first thirty (30) words of the content would be displayed. The title of the service would be a permalink taking the user to that service’s page.
 
<img width="405" alt="figure-3" src="https://user-images.githubusercontent.com/61286557/229973127-cfe70e91-4d2a-4aea-9c26-99cf53a5480c.PNG">
Figure 3



## Query 4
### Location: archive-event.php
### Description: 
All posts for post type “event” are displayed with a dateTime() function that uses a custom field called event_date to format the day/time/year of each particular event. The title of the event is displayed along with an excerpt if available. However, if no excerpt is available then the first 18 words of the event are displayed. All events have a permalink called “view details” that takes the user to that single event’s page.
 
<img width="317" alt="figure-4" src="https://user-images.githubusercontent.com/61286557/229973247-68f0db11-30f0-4225-8726-4d5794a42bd3.PNG">
figure 4



## Query 5
### Location: archive-service.php
### Description: 
Post type “testimony” is used to list all the testimonies of past clients. The clients’ testimonies are listed firstly, with their names being listed at the end of each testimony.
   
<img width="239" alt="figure-5" src="https://user-images.githubusercontent.com/61286557/229973281-fc96b23d-3792-47f1-a7a9-61cd84272ea1.PNG">
figure 5



## Query 6
### Location: page.php
### Description: 
The page is firstly checked for a parent page. If found then the page title and content is displayed. Child pages are then checked for, and if any child pages are found the title of the child page is displayed as a link taking the user to that child page. 
 
<img width="431" alt="figure-6" src="https://user-images.githubusercontent.com/61286557/229973344-74a15faf-5519-4c6a-ba45-2226348a99b1.PNG">
figure 6


## User Roles
### Administrator – has access to entire backend and can edit all general capabilities, including the 
dashboard, files, etc, can edit theme options, services, fields and events. They also possess the 
ability to create, edit, delete and read any post, including private posts. All pages can also be 
edited, created, deleted or read by the admin. Plugins are also managed by the admin as well as 
users and their roles.
### Service Coordinator – can edit all services as well as read posts.
### Author - can edit, delete and publish posts, as well delete and edit already published posts. They 
can also upload files.
### Editor – can manage links and moderate comments. They also have the ability to edit, create, 
delete and read any post or page.
### Event Planner – can delete, create, publish or read any event.



## Users
### UN: admin
### PWD: admin
<hr>
### UN: chad
### PWD: chad
### UN: jahmel
### PWD: jahmel
### UN: kareem
### PWD: kareem
### UN: keon
### PWD: keon
### UN: phaedra
### PWD: phaedra
