# Backend

Why our backend looks the way it does.

## Express.js over Laravel

The original backend was built using Laravel, which is more structured and opinionated than Express.js. While Laravel is a great framework for building web applications, it has a steep learning curve, and the benefits it provides are not necessary for our use case.

What we need is a lightweight framework that can handle a high volume of concurrent requests, and doesn't force any sort of structure on us to make sure we are always able to modify the functionality of the system on any level we want.

Express.js is a minimalistic and unopinionated framework that is well suited for our needs. It is also a popular framework with a large community, which means that there is a lot of documentation and support available.

Beside it granting us finer control over the architecture, it is also a solution that aligns with our performance requirements, as it ensures optimal handling of high volume, which is a critical requirement for this system as we've seen in the past years of horrible course registration experiences.

## MongoDB over MySQL and SQL solutions in general

The original backend was built using MySQL, a relational database. While relational databases are great for storing structured data (which at first looks like exactly what one would need for a students information system), they are not the easiest to deal with when it comes to horizontal scaling, which is definitely a must with the amount of students registering every year.

MongoDB's horizontal scalability and sharding capabilities position it as the optimal choice for our project's anticipated growth. This architecture ensures our database system remains performant even under increased data loads.

Also, one of the reasons we a opted for a NoSQL solution is the ambiguity we were dealing with in the beginning. Yes, it is a students information system, how creative could the data model get? Well, when we first started, we didn't get the help we were expecting from the university, and we had to figure out a lot of things on our own. This resulted in a lot of ambiguity in the data we were dealing with, and we had to change the structure of the database a lot of times. This is where MongoDB's flexibility comes in handy, as it allows us to change the structure of the database without having to worry about migrations and other issues that come with SQL solutions.

# Frontend

## React.js

This is gonna be a short one. We chose React.js for the frontend because it is the most popular frontend framework out there, and it is the one we are most familiar with. It is also a great choice for our use case, as it is a component based framework, which means that we can easily reuse components across the application, which is a great way to ensure consistency across the application.

You might be thinking: "Angular also provides a component based architecture, and it's also what the original frontend was built with, so why not use it?".

Well, Angular is a great framework (not really), but it is a lot more opinionated than React.js, and it is not as flexible. It is also a lot more complex, and it has a steep learning curve, which is not ideal for a project that is being developed by a team of students who have assignments and exams to worry about.

## Chakra UI

It was the simplest to setup, which allowed us to start producing MVPs right away. It also has a lot of components that are very useful for our use case, and it is very well documented.

One of the key advantages of Chakra UI is its collection of components that are particularly useful for creating tutorials and guides for first-time users. Components like popovers, tooltips, overlays, and more, make it easier to provide interactive and informative experiences for users who are new to the system, improving the onboarding process and reducing the learning curve.

## TanStack Table

It's probably the coolest headless UI library out there. It is very well documented, and it provides a lot of features that make it easy to customize and use. Without it, the development of the editable tables components in the student affairs employees' view would have probably taken a lot more time and effort.
