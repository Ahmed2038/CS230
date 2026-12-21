# CS-230 Operating Platforms — The Gaming Room Portfolio

This repository contains my completed Software Design Document (`Ahmed Alsaeedi CS 230 Project Three.docx`) for *The Gaming Room*.

## Project Reflection

### 1. Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design?
The client was The Gaming Room, and they needed a software design to expand their Android game, *Draw It or Lose It*, into a multi-platform web application. The goal was to let players join games from computers, tablets, and phones using a web browser without having to install separate native apps for each operating system. The requirements included supporting multiple teams and players, ensuring unique names and IDs through a single `GameService` instance, keeping timed rounds synchronized across networks, and supporting a large number of concurrent users.

### 2. What did you do particularly well in developing this documentation?
I did a strong job organizing the design into clear sections—moving from the executive summary, requirements, and constraints into the domain model, platform evaluation table, and detailed architectural recommendations. I also clearly connected technical decisions (like using Java with Dropwizard on Linux, PostgreSQL for persistent data, Redis for active match state, and WebSockets for live round timers) directly back to the game's actual needs.

### 3. What about the process of working through a design document did you find helpful when developing the code?
Working through the design document before coding made the structure of the program much clearer. Mapping out the `Entity` base class, inheritance for `Game`, `Team`, and `Player`, the Singleton pattern for `GameService`, and iterators for checking duplicate names helped prevent messy design mistakes and gave me a clear blueprint to follow.

### 4. If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?
If I revised one part, I would expand the distributed systems and testing sections with more specific diagrams and measurable benchmarks—such as a visual diagram showing how the load balancer, Java servers, Redis, and PostgreSQL connect, along with concrete load-testing targets for WebSocket latency. That would make it even easier for developers and stakeholders to picture the full deployment.

### 5. How did you interpret the user’s needs and implement them into your software design? Why is it so important to consider the user’s needs when designing?
I focused on making the game easy to access and reliable to play across different devices and internet connections. By choosing a responsive HTML5/CSS3/JavaScript client, players on Windows, macOS, Linux, iOS, and Android can all play together smoothly, and adding automatic WebSocket reconnection with a grace window protects mobile players who briefly lose signal. Considering the user's needs matters because a technically strong backend doesn't help if the game is slow, hard to access, or frustrating for real players.

### 6. How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?
I approached the design by starting with the core business requirements and constraints, then comparing platform options side-by-side before picking specific architectures for storage, memory, networking, and security. In the future, I would keep using layered architecture planning, design patterns, and side-by-side platform evaluation tables so every technical choice is justified by cost, performance, and maintainability.
