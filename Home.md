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

In the index.html page, you can find all necesary reference to navigate in the project:

>     <script type="text/javascript" src="scripts/assets/jquery.min.js"></script>
>     <script type="text/javascript" src="scripts/assets/bootstrap.bundle.min.js"></script>
>     <script type="text/javascript" src="scripts/assets/jquery.steps.js"></script>
>     <script type="text/javascript" src="scripts/assets/jquery-ui.min.js"></script>
>     <script type="text/javascript" src="scripts/assets/jquery-validate.min.js"></script>
>     <!--Angular Scripts-->
>     <script type="text/javascript" src="scripts/lib/angular.min.js"></script>
>     <script type="text/javascript" src="scripts/lib/angular-route.min.js"></script>
>     <script type="text/javascript" src="scripts/lib/angular-ui-routing.js"></script>
>     <script type="text/javascript" src="scripts/lib/angular-sanitize.min.js"></script>
>     <script type="text/javascript" src="scripts/lib/ngStorage.min.js"></script>
>     <script type="text/javascript" src="scripts/lib/dirPagination.js"></script>
>     <!-- Load app main script -->
>     <script type="text/javascript" src="scripts/app/app.js?v=1.0.0.0"></script>
>     <!--Services-->
>     <script type="text/javascript" src="scripts/app/services/authInterceptorService.js?v=1.0.0.0"></script>
>     <script type="text/javascript" src="scripts/app/services/authService.js?v=1.0.0.0"></script>
>     <script type="text/javascript" src="scripts/app/services/appServices.js?v=1.0.0.0"></script>
>     <!-- Call Controller -->
>     <script type="text/javascript" src="scripts/app/controllers/HomeController.js?v=1.0.0.0"></script>
>     <script type="text/javascript" src="scripts/app/controllers/MenuController.js?v=1.0.0.0"></script>
>     <!--Custom Components-->
>     <script type="text/javascript" src="scripts/app/Components/cGridColumns/c-grid-column.js?v=1.0.0.0"></script>
>     <script type="text/javascript" src="scripts/app/Components/cLogin/c-login.js?v=1.0.0.0"></script>
>     <script type="text/javascript" src="scripts/app/Components/cRegister/c-register.js?v=1.0.0.0"></script>
>     <script type="text/javascript" src="scripts/app/Components/cBank/c-bank.js?v=1.0.0.0"></script>
>     <script type="text/javascript" src="scripts/app/Components/cBranch/c-branch.js?v=1.0.0.0"></script>
>     <script type="text/javascript" src="scripts/app/Components/cRating/c-rating.js?v=1.0.0.0"></script>
>     <!--Custom Directives-->
>     <script type="text/javascript" src="scripts/app/directives/cdContainer/cd-container.js?v=1.0.0.0"></script>
>     <script type="text/javascript" src="scripts/app/directives/cdRating/cdRating.js?v=1.0.0.0"></script>

Routing Logic: The routing logic contains how the user will navigate through the web application.

> angular
>     .module('app')
>     .config(function ($stateProvider, $routeProvider) {

>         $stateProvider
>             .state('in', {
>                 url: '',
>                 abstract: true,
>                 views: {
>                     'header': {
>                         templateUrl: 'include/header.html', controller: 'MenuController'
>                     },
>                     'content': {
>                         template: '<div ui-view></div>'
>                     },
>                     'footer': {
>                         templateUrl: 'include/footer.html', controller: 'MenuController'
>                     }
>                 }                
>             })

>             .state('in.home', {
>                 url: '/', templateUrl: 'views/home.html', controller: 'HomeController'
>             })

>         $routeProvider.otherwise(function ($injector) {
>             var $state = $injector.get("$state");
>             $state.go('in.home');
>         });
>     });

in the startup class is the logic for login and authentication purpose. this class calls the OwinAuthorizationServerProvider for login access and inside the userscontroller.cls the GetUserData method returns the user information associated to the logged user to the web application. This information is stored in the angularjs services AuthService developed for this manage security logic in the client side.

* Startup.cls
* OwinAuthorizationServerProvider.cls

In the scripts folder locate the following directories to see the components, controllers, etc:
* app
* Components
* Controllers
* Directives
* Services