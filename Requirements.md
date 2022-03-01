## Requirements

### System Purpose
To create diagrams for UI Wireframes and IFML Charts.
This should (obviously) be easier for the user then creating them by hand. 
We have a set of requirements which can be sub divided into functional and non-functional. Here you can see in depth descriptions of each requirement or click the wiki page [Requirements Chart](https://github.com/Project-Marduk/ProjectRepo/wiki/Requirements#requirements-chart) for condensed details.

**F- = a Functional Requirement**

**N- = a Non-Functional Requirement.**

### Frontend req.
* N- The system will have a frontend UI on:
    * Desktop USING JavaFX
    * Web USING Vue.js
* N- the web Front end will on DOCKER ran on the cloud
* F- Both UI's are able to handle 
    * User login
    * Data Management
    * Access and Use the functionality of the backend

### Backend req.
* N- The backend and front end will be connected by a REST API
* N- The system's backend will be server side USING Javalin

### User & File req.
* F- The system will have USERS
* F- Diagrams will be associated with USERS (user owns, or has access to a diagram)
* F- Users can save their diagrams into FOLDERS
* F- Users can Load their Saved Diagrams
* F- Users can export the diagram for a PNG of SVG Format
* F- EXTENSIBLE VALUE: The system should be extensible so that: multiple people can edit the same file.

### Diagrams req.
* N- The system will handle the diagram USING vectors
* F- Diagrams can be:
    * Created
    * Viewed
    * edited
    * saved
    * loaded
    * exported
* F- The systems should provide quick access to:
    * UI Wireframe:
        * Outlines
        * Descriptions & Text
        * features
        * action flow
    * IFML Diagrams:
        * Shapes
        * Connections
        * Descriptions & Text
    * Plain Text on its own.
* F- Diagram elements should be:
    * movable
    * resizable
    * colorable
    * creatable and delete-able
    * Transformable: stretching and squashing (For Arrows in the IFML chart)
    * Rotatable (Also primarily for Arrows, but could be useful to the user on other things)



***

***

## Requirements Chart


## The Assignment:
The above requirements have been extracted from the following:

### Our Prompt
Develop a tool that allows a user to:

Design and/or prototype a User Interface including the ability to:
* Construct both UI Wireframe and IFML Diagrams using a vector drawing approach
* Be capable of viewing and editing both types of diagrams
* Associate diagrams to a specific user and be able to save these into "folders" associated with the user
* Be extensible to later allow collaborative editing
* Be able to export diagrams to either PNG or SVG formats
* Each of these functions should be provided by both the Web and Desktop UIs

### Project Overview

General Project Requirements:

* As a team you will need to implement the following major components
    * A client desktop application implemented using JavaFX
    * A backend server and a web frontend implemented using Javalin and Vue.js
    * Both UI's should provide similar functionality, which includes the basic functionality (common to all projects)
        * User Login
        * Data management
        * REST API
    * The web frontend and server should be capable of being containerized using docker and deployable to the cloud
    * Your team will need to determine their testing strategy/frameworks
* As part of this, your team will need to use Scrum and Essence to guide your endeavor towards completion
    * Your team will need to fill in the details such as the programming language or languages you will be using
    * Your team will need to identify the exact underlying frameworks that will be used to implement parts of the project such as the User Interface for the client and the server microservice.
    * Your team will also need to determine how it plans to document the requirements of the system (i.e., user stories or use cases)
    * Your team will need to host the project on GitHub (as a private repo) and provide access to your professor for grading. Your professor's GitHub username is [REDACTED].
    * Your team will need to setup a GitHub project, as this is where you will create your project board, and set up your backlog.
        * Your team will need to create items in the backlog before sprint planning, and demonstrate the completed items during the sprint review

Minimum Viable Product 

As each project is different, each team will be required during the first week to identify the MVP of their project. This MVP must be completely functional and contain the general requirements (Desktop and Web UIs + server backend) while providing key features of the product. Also, note that each team will need to take into account that they will need to learn about the domain of their project as well as the tools necessary to implement the project.
***
