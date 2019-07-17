## Project planning

This wiki contains hints for team planning.

You do not need to do everything or do much more, up to each team 😄.

Doing proper planning is often key to success. It will keep the team focus and in synch, ensuring everyone is working in the same direction.

But remember that a plan seldom survives the first contact with reality and you will need to re-plan. Therefor keep the plan on a higher level.

The process of planning is often more important then the actual written down plan. It will force the team to think through the requirements, what the tasks are, how to divide the work etc. This is more important then a 100 page Word document.

## Things to think about during the planning

* Make sure you understand the requirements. If it is unclear, make assumptions and/or ask. Often you need to make and assumption while waiting for a clarification (sometimes you will never get a clarification)
* Figure out the main tasks. Not too many, not too few. Between 10-30 tasks or you are getting into too much details
* Decide the order to do things 
* Decide who will do what. It can often be better to work two persons on the same task if the area is new. And most important of all, you are still a team so help each other
* Set a couple of target dates. No need for every task but maybe "Have the first version of REST API with face data in 2 weeks"
* Decide what technology to use - Java, Javascript, Play, React etc
* Try to identify risks, e.g. "We do not know how to make a request from a React App to a REST API". Try to solve the risks early in the project
* Think about quality. What will you do to get good quality? Agree on a few things in the team.

## Example task list

To help you plan your projects and get you going. I will share one possible task list

* Make a drawing of the UI on paper. This will help me understand the requirements and agree in the team how the app should work. One drawing of each screen. (use paper, do not get stuck on details). This is also called creating "Mockups"
* Identify React components from the mockups
* What domain models will we need? What properties do each model have? Look at the mockups, what kind of objects do you see and what data do each object have? 
* What REST APIs will we need. Write down the paths
* Now you can split the team in two - Front-end and backend

**Front-end**

* Create a Git repo on Github, commit an empty React app
* Look at the mockups, what React components will be needed? RestaurantList, RestaurantOverview (in list), RestaurantDetail (after clicking on RestaurantOverview), Map (map with pins for each restaurant) etc
* Implement the RestaurantList and RestaurantOverview using hardcoded data (do not load from server)
* When this works and it looks good, figure out how to make a call to the rest api to get the data
* etc

**Backend**

* Create a Git repo in Github, commit the an empty Play app
* Create your domain objects
* Read up on Entity annotations. What exists? Witch to use for each property?
* Write some unit test
* Implement all of the REST API your agreed on in the team. Only implement the controllers and return hardcoded/fake data. This will allow the front-end team to start using the APIs
* Start connecting one REST API at the time to the DB, remember to add error handling.
* etc

**Wireframes**

Creating wireframes can be a very good and practical way of driving requirement.
It is a very visual, collaborative and fun way to get to the next level of details.
It will help the team align and work towards the same direction.

[Introduction to Wireframes](https://medium.theuxblog.com/introduction-to-wireframing-and-its-principles-a43b19f97807)

Good luck!