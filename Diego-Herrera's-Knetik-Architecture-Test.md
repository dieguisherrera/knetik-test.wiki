Before starting the project, it is important to highlight the relevance of applying agile methodologies in IoT development, with an incremental and iterative approach, in addition to empowering the development team to self-organize and advance with efficiency and speed. The ultimate goal is to achieve flexibility, since the requirements are not final and are prone to constant improvements and changes, so that scalability is very important, thinking not only of the increase in the number of connected devices, but also considering future integration with different communication protocols, API's, services, etc.

We start by defining the objectives to be achieved and generating 3 specific epics for the development of the solution, which will serve as milestones. These will be the starting point for the team to internally follow a Scrum Agile model with three sprints (1 for each epic). Each epic is accompanied by a set of user stories, which can be adjusted at the first sprint planning meeting.

The next task is the selection of IoT technologies and platforms to achieve the objectives and have to be compatible with the proposed hardware, as well as with the communication protocols provided. But in addition it must take care for a high degree of flexibility to incorporate other modules in the future, more devices and protocols.

Finally, the development architecture help as a guide for the implementation of the solution.

**### Goals**

* Launch a prototype quickly that should be cost effective to demonstrate the impact on the business.
* After that, the essential functionalities can be adjusted and the needs of the business, with the client validation to make adjustments based on what has been learned.
* The application should focus on improving customer operations, achieving better efficiency and cost savings.
* Generate a user-friendly experience that generates added value in the application
* Identify growth opportunities, new businesses, specific client objectives and improvements for future developments.

Identifying together with the client the business model and the value proposal of the solution, will help us to better guide the efforts of the solution and advance in the following stages in a better way.

**### Epics (milistones)**

Not only the epics could be defined in this stage. Along with the initial plan, costs could be assessed. The epics aim to deliver a first full version in 3 weeks, with a team of 3 developers (1 leader and two fullstack developers).

**Epic One**
* Conceptualization of the UX user experience.
     * Sketch of the proposed solution. Definition of the initial screens on paper.
     * Initial interface proposal, validation with client. It consists of a design of the interfaces to be used    
     * This objective will be in charge of 1 developer together with the leader in constant communication with the client. It will last 1 week (5 working days)
     * Deliverables:
          * Validated screens and interfaces design

* Configuration of the selected development plattforms
     * Configuration and testing of the thermostats and gateways kits
          * Connectivity tests
          * Selection and testing of the provider's API functions to be used.
     * Mount a node.js server with DB mongo
     * Design and implement the catalogs in DB to manage:
          * Devices
          * Gateway
          * Users and authorizations
     * User authentication through Auth0 service.
     * Installing Angular6 development environment with angular-cli and the necessary packages
     * Planning of continuous delivery, dockerization and repository management with GIT.
     * Definition of the testing and production environments. The domain where the system will be present in production is configured, the SSL certificates will be established.
     This objective will be in charge of 1 developer in coordination with the development leader. It will last 1 week (5 working days). This objective may depend on or would be accelerated depending on the platform in the cloud that KNETIK uses for these projects.
     Each objective advances in parallel, so in total this epic lasts 5 days.

**Epic Two**
* Development of BackEnd. It consists of the implementation of a communication and security layers so that only authenticated users can make use of the endpoints that allow controlling and managing the devices, as well as maintaining an organized catalog of the gateways and their devices. 1 Developer are responsible for this objective.
* Development of FrontEnd. The interfaces defined in the previous epic will be developed. It starts with the development in preference at this order:
     * Development of the modules of the Angular application
     * Creation of the components
     * Creation of the services, which will connect with the endpoints generated in Backend through WebSockets.
     * Routing and authentication management
     A developer will take care of this process. The leader will be responsible for providing support and guiding the development of frontEnd and BackEnd. It is expected to finalize the development in maximum 7 days.

**Epic Three**
Deployment of the solution, testing and UAT (User acepptance tests). The process is iterative together with the client to make the necessary adjustments
* The system for unit tests will be deployed in debug mode. The tests will be crossed between the members of the development team with code reviews. Duration of 1 day
* Once the unit tests have been validated, the system to perform the UAT user acceptance tests will be deployed in a production environment. 2 days.
* An additional day is provided for adjustments and correction of errors and bugs.
* Delivery and deployment to the user.
In total this stage will last a maximum of 4 days.


**Proposed technologies**

The selection of the technologies to be used and the development and architecture model, aim to achieve the following specific objectives for an IoT project of this type, considering the desired flexibility and scalability.

* Open platform for flexible integration.
     * When mounting a node.js server with GraphQL that acts as an intermediary with the supplier's API, it becomes easy in the future to incorporate new providers without affecting other layers such as data or frontEnd.

* Scalable platform
     * When using docker, easily scalable containers are created that can even be migrated to more complete and integrated cloud solutions.
* Mongo DB has scalability in mind for many devices
* Rapid development tools.
     * For BACKEND (More description of why this selection in the architecture description)
          * Node.js
          * Hapi server https://hapijs.com/
          * Apollo graphQL https://www.apollographql.com/
          * MongoDB
     * For FrontEnd (More description of why this selection in the architecture description)
          * Angular6 (cli) https://angular.io/
          * Auth0 https://auth0.com/
          * WebSockets (to connect to the Apollo GraphQL Subscriptions)
          * Devextreme Angular components https://github.com/DevExpress/devextreme-angular
* Edge capabilities and cloud computing
   In the future is important to consider development in the edge to support more actionable outputs in real time for the devices, integrating with cloud solutions for managing analitics and big data
* Remote device managment. Device / Protocol agnostics
     * Now the provider brings the API, but in the future it is better to consider agnostics connections to devices that do not depend on specific protocols or services.


**General Architecture**

![](https://doc-0s-04-docs.googleusercontent.com/docs/securesc/m9g8o0ts8n7tp228t53gvvkd428asfup/2rok55vfuh667nb6gfbegn8bt18o0pq8/1531699200000/01358568445406951225/01358568445406951225/1izlVs2sp8Ab__y-xPFqnvlYzThMyKBPa?nonce=urove820muvpc&user=01358568445406951225&hash=lno79g987mgq3d7gp326d6b47p696e8a)

Hapi server is a framework that allows us to build applications and services on node.js in a simple way.
Apollo allows us to develop on the supplier's REST API and extend the functionality to include new and better features. The important thing is to separate the data store not depending on the middle connectors. The idea is to support all kinds of future interfaces to control those devices, that nears to the natural language. GraphQL allow to develop queries and mutations that are powerfull than simple REST. GraphQL Subscriptions are a powerful feature that makes it easy to receive updates from a backend server in real time using a technology like WebSockets on the angular frontend. https://alligator.io/angular/graphql-subscriptions/. 
Real time data, notifications and updates are very important in IoT developments. The other possibility is to use socket.io.

The idea is to develop a connection with Mongo DB throw GraphQL mapping the Provider API, adding features to control user access permissions and other features that could be added in the future. At the same time it is possible to add other's providers in the future without changing the FrontEnd or Data layer.

Auth0 allow us to control the authentication, connecting directly to the mongoDB to control users. In that way is more simple to  manage user permisions, allowing rigth access to control or admin the devices, or even the gateways.