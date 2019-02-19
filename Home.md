# Bank Database rating application

The purpose of this application is rate the branches of each bank institution in the dominican republic. The rating will be measured using a five (5) start rating system where  one (1) is bad and five (5) great.

For testing purpose:
user: elymichael@gmail.com
Password: Admin123

## Backend side:
### Project type: Web Api.

**Framework:** [.Net 4.6.1] Microsoft asp web api 2, Entity Framework 6.0, The security was implemented using Microsoft Owin libraries.

**Database:** Microsoft SQL 2014, Local DB loaded in the project inside App_Data folder.

## Frontend side
**Client framework used:** AngularJS 1.7, other JS libraries used: JQuery and Bootstrap for patter design. The logic of the client application is located in the folder web and the started page is index.html. The logic for the aplication is located at: scripts/app/app.js file and you can see the rest of the js scripts inside the app root folder.

The web application was developed using single page application technology.

***

## Application Purpose
The purpose of the application is give the user the ability to view banks rating and general information at the same time the user can rate the banks based on a five-star scale. Each bank can have multiple branches and the ratings will be branch-base, the overall rating of the bank will be calculated based on the branches ratings. The user should be able to see the last time the bank/branch information was updated.

The solution must have two main components:

**• Restful API**

**• Web application (SPA preferably)**

In this model, the banks can use the API to query the ratings also update the bank information, add and/or remove branches, each bank must provide a valid API key/token to access/query its ratings and update the information. Each bank must be registered as a client and the key/token associated to it. Banks should be able to see ratings either per branch or globally, also the bank must have the ability to see the historical ratings at a given date. The users must be registered to rate a bank and only one rating per user per branch is allowed, to be able to rate a branch, the user must be logged in.

Once the user is logged in, it can rate a branch by just clicking the Rate button in the selected branch. If
the user has not logged in, the rate button should be disabled, and the Login/Register options should be
visible at the top. If the user has already login, the logout option should be visible.

