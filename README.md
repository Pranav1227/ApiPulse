# ApiPulse
Every API has a heartbeat. We help you keep it healthy.

ApiPulse is an API and website health-monitoring application designed to
check whether endpoints are available, measure response times, identify
failures, and help developers stay informed when a service goes down.

The idea behind ApiPulse comes from a simple analogy: just as a doctor
checks a person's pulse to understand their condition, ApiPulse
regularly checks the health of APIs and websites.
Project status: Learning project --- currently in planning and
development. Features listed below are intended project goals and may
not be implemented yet.

Why ApiPulse?
An unavailable or slow API can affect an entire application and its
users. ApiPulse aims to give developers a central place to monitor their
endpoints, understand service health, and investigate incidents.
Planned features
- Endpoint monitoring --- add and monitor website URLs and API
  endpoints.
- Scheduled health checks --- automatically send periodic requests
  to monitored endpoints.
- Availability tracking --- record successful checks, failures,
  and uptime.
- Response-time monitoring --- measure and visualize endpoint
  response times.
- Failure detection --- identify HTTP errors, timeouts, and
  unreachable services.
- Incident history --- review when an endpoint became unavailable
  and when it recovered.
- Notifications --- send alerts when a monitored service goes down
  or recovers.
- Dashboard --- view endpoint status and overall monitoring
  information in one place.
- User accounts --- manage monitored endpoints securely.
Technology stack
  Layer                             Technology
  Frontend                          Angular
Backend                           Java, Spring Boot
Database                          MySQL
API communication                 REST APIs
Build and dependency management   To be finalised during setup
How it is intended to work
1. A user adds an API endpoint or website URL.
2. ApiPulse stores the monitoring configuration.
3. A scheduled backend task sends a request to the endpoint at the
   configured interval.
4. The application records the response status, response time, and
   check result.
5. If a check fails or the endpoint recovers, ApiPulse can create an
   incident and trigger a notification.
6. The dashboard presents current status and historical health
   information.
Getting started
The project setup is in progress. Installation instructions, environment
configuration, database scripts, and run commands will be added as the
application is built.
Prerequisites
The planned development environment will require:
- Java JDK
- Node.js and npm
- Angular CLI
- MySQL Server
- An IDE such as IntelliJ IDEA or Visual Studio Code
Exact supported versions and setup commands will be documented after the
initial project configuration is complete.
Learning objectives
ApiPulse is being built as a practical way to learn and apply:
- Java fundamentals and object-oriented programming
- Spring Boot application development
- REST API design and implementation
- MySQL database design and SQL
- Angular components, services, routing, and forms
- Backend scheduling and background tasks
- Exception handling, validation, and logging
- Authentication and application security
- Full-stack application integration
Project roadmap
- [ ] Set up the Java and Spring Boot backend
- [ ] Configure the MySQL database
- [ ] Build the first REST APIs
- [ ] Create the Angular frontend
- [ ] Add user authentication
- [ ] Implement endpoint management
- [ ] Build scheduled health checks
- [ ] Store monitoring results and calculate uptime
- [ ] Add response-time charts and incident history
- [ ] Implement email notifications
- [ ] Add tests and deployment configuration
Project structure
The intended repository structure may look like this as development
progresses:
ApiPulse/
├── backend/       # Java + Spring Boot application
├── frontend/      # Angular application
├── database/      # SQL scripts and database notes
└── README.md
Contributing
ApiPulse is currently a personal learning project. Suggestions,
feedback, and ideas are welcome.
License
A license will be added when the project licensing decision is made.
ApiPulse --- Check the pulse. Detect the problem.
