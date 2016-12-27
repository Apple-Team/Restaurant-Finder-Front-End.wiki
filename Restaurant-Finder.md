## TEAM MEMBERS

1. Sridevi Akondi

2. Bodapunti Manisha

3. Veluri Sai Sruthi 

4. L. Kshamitha

## PROJECT PLAN

### Front End Major Tasks:

1.	Create UI for Home Page using React 
2.	Show the example data (30 restaurants) as a collection on the home page
3.	Provide Signup and login forms/popups for Administrator 
4.      Create administrator UI for adding, deleting and updating restaurants
5.	Display nearby Restaurant List based on their location
6.	Display a detailed description when the user clicks on a particular restaurant 
7.	View the listed Restaurants on the map as pins
8.	Show the homepage and Facebook page URL of the selected restaurant 
9.	Filter the restaurants based on their working hours 
10.	Provide functionality to identify the restaurants by cuisine


**MLV:** Great. I think item 3, 4, 5, 6 can happen after 7. Make sure you have the basic functionality working before moving to more difficult functionality. Basic functionality for me is Show list, Show details, Show map. Filtering etc comes after.

**MLV:** Consider adding a simple login for the administrator UI for managing restaurants.

### Back End Major Tasks:

10.	Create a database for the example data
11.	Create spatial database for storing the restaurant locations
12.	Identify the location of the user and retrieve its nearby restaurants from the database **MLV:** No need to store the users location in the database, it is sent in the request when the user does a search.
13.     REST APIs to dynamically store the registered administrators
14.	REST APIs to manage the database according to the modifications(adding, deleting and updating restaurants) made by    
        the administrator
15.     Simple authentication and session management for the administrators once they login
16.     REST APIs to retrieve the restaurants based on filters
17.	Provide functionality to call
18.	Integrate front end and back end using REST API

**MLV:** I think this section needs a little more work. What REST APIs will you need? Look at the other teams plan for inspiration 😄 

### Additional Tasks:

18. Create signup and login forms/popups for users and manage their details
16. Rating for the restaurants based on the service
17. Get directions of the selected restaurant from the current location on the map
19. Create an online home delivery filter for the example data (A filter to display the home delivery restaurants near the  
    location provided)    
    

**MLV:** I think `Create a user account` should be at the top.
  
## SCHEDULE-

1. UI Development for home page, administrators and the restaurants- (2-3) weeks
2. Database connectivity - 1 week (should be done alongside 1)
3. Creating database to store administrator details and their authentication - 1 week (should be done alongside 1) 
2. Creating database (CRUD operations) (preferably using MySql or SQLite) and retrieve the restaurants based on the 
   filtering- 1 ½ week 
5. Locating Restaurants on map - 2 ½ weeks
3. Call functionality - 1 week
4. Integrating frontend and backend - 1 week (should be done every 2 weeks to check the functionality of the modules) 
6. Additional Tasks to complete	- (2-3) weeks
 
**MLV:** Will everything happen in serial or will you do some work in parallel? Can you please provide a little more details? What will you start with? What part of the UI?

**MLV:** It looks like the understands the project, great. I like you to think a little more about what you will do and in what order. The front-end part looks good but you need to provide more details about the backend so I can see that you understand what you need to to. Think a little more about the schedule before our FaceTime meeting. Please update the plan and start on the implementation, good luck!



