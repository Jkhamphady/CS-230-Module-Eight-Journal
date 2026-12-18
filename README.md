# CS-230-Module-Eight-Journal

# CS 230 Portfolio: Software Design Document

This repository contains my completed software design document for The Gaming Room's Draw It or Lose It project. My answers to the reflection questions are below.

## Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design?

The client was The Gaming Room, a company that wanted to expand its existing game, Draw It or Lose It, into a web-based application that runs on multiple platforms. The software had to support multiple games, with multiple teams in each game and multiple players on each team, and every name had to be unique. It also needed exactly one GameService instance while the application was running, and the design had to leave room for the game to grow.

## What did you do particularly well in developing this documentation?

I did best at explaining how the parts of the application fit together. I tied the design back to the client's requirements and wrote the technical sections so both the client and the development team could follow them. The UML diagrams helped most, because they showed how games, teams, and players relate.

## What about the process of working through a design document did you find helpful when developing the code?

Writing the design first meant I knew what I was building before I started coding. Learning the Singleton pattern showed me how to guarantee a single GameService instance, and mapping the relationships between games, teams, and players showed me where inheritance made sense. When something broke later, the plan gave me a reference for what the code was supposed to do, which made troubleshooting easier.

## If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revise the system architecture section, specifically how the application handles many users at once. I would add examples of how the servers and clients communicate and how data is stored and shared. I would also cover what happens when a server goes down or a user loses their connection.

## How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?

I started with what The Gaming Room wanted the application to do: support multiple teams and players, keep names unique, and keep game information consistent. Those requirements drove my choices, including the Singleton pattern, unique identifiers, and the relationships between classes. I also accounted for multiple platforms, security, and future expansion. User needs matter because the software exists to solve someone else's problem, and an application can work perfectly from a technical standpoint and still fail if it doesn't do what the client expected.

## How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?

I broke the project into smaller parts and worked through each requirement one at a time. After identifying the main components and how they would interact, I used object-oriented concepts, UML diagrams, and design patterns to organize them. Before making my recommendations, I compared operating systems and thought through memory needs, security, and scalability. On a similar project I would also test more scenarios, write down why I made each design decision, and plan for how the application changes as users and features are added.
