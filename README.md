Client Summary and Software Requirements

The client for this project was The Gaming Room, a company that developed the game Draw It or Lose It. At the time of the project, the game was only available as an Android application. The client’s goal was to redesign the application as a web-based, multi-platform system so it could reach a broader audience across desktop and mobile devices. Key requirements included supporting multiple teams and players, enforcing unique game and team names, and ensuring that only a single authoritative instance of the game service exists in memory. The design also needed to support scalability, security, and long-term maintainability.

Strengths in Developing the Documentation

One area I performed well in was translating the client’s business and technical requirements into a clear, structured design. The document explains how object-oriented principles and design patterns directly support the client’s needs, particularly around uniqueness, concurrency, and scalability. I also effectively evaluated multiple operating platforms (Linux, Windows, macOS, and mobile devices) and tied those evaluations back to real deployment concerns, rather than treating them as abstract comparisons.

Value of the Design Document Process

Working through the design document before implementation helped clarify architectural decisions early, especially regarding platform selection, memory management, and distributed system behavior. Defining constraints and recommendations up front reduced ambiguity and made the overall design more intentional. The process helped ensure that design choices, such as recommending Linux for server hosting and using a client-server architecture, were driven by requirements rather than assumptions made during coding.

Areas for Improvement

If I were to revise part of this work, I would strengthen the explanatory depth connecting the provided UML domain model to the system’s runtime behavior. While the UML diagram itself was supplied by the course, I could improve how explicitly each class and relationship is tied to concurrency control, memory safety, and multi-user access in a distributed environment. Expanding those explanations would make the document even clearer for developers unfamiliar with the project.

Interpreting and Implementing User Needs

I interpreted the user’s needs by focusing on reliability, consistency, and accessibility across platforms. Requirements such as unique game and team names and a single active game instance were addressed through the use of established design patterns, particularly the singleton and iterator patterns. Considering user needs is critical because design decisions directly affect usability, performance, and trust in the system. A design that fails to account for real user interaction patterns risks instability and poor user experience, even if the software is technically functional.

Design Approach and Future Strategies

My approach to software design was to begin with requirements and constraints, then map those needs to architectural decisions and operating platform recommendations. I focused on separation of concerns, scalability, and alignment between application-level design and operating system capabilities. In future projects, I would continue this structured approach and place additional emphasis on early validation of design decisions, potentially through lightweight prototypes or more detailed architectural diagrams to further reduce risk before implementation.
