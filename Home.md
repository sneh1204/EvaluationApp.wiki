Evaluation App is an android app where the admin can create examiners and teams for the poster competitions. Examiners can evaluate the teams by answering the survey questions.

### Libraries used - 
- Material Design UI
- AuthO
- Okhttp
- ExpressJS
- JSONWebToken
- BCrypt
- MongoDB
- NodeJS
- Twilio

### Features -
- Admin Authentication (Login, Register) is done by AuthO.
- In Admin Portal, the admin can create examiners, teams.
- Examiners will get a Twilio SMS containing username and password.
- Examiners can log in using a username and password.
- Examiners can evaluate any team.
- The survey questions are presented in a usable way to the user.
- The overall average scores based on all the examiners for the different teams are presented on the app
- Better UI with Material Design.


### Database design -
MongoDB is used to store the user's information.
Auth, Examiner, Teams collections are used.

### Web Part -
1. NodeJS and Express framework to used create this app.
2. Heroku(Server) is used as an online provisioning provider. 
3. Sign in, Log in, and Logout features are created using tokens.

### The API Schema:

Base URL - > https://aqueous-anchorage-82599.herokuapp.com/

* **POST** - auth/login - Authenticates a User and returns Token. `Parameters - email, pass. (urlencoded)`
* **POST** - auth/signup - Registers a Examiner profile and return Token. `Parameters - email, pass, fullname. (urlencoded)`
* **GET** - profile/view - View your User profile. `Headers - Your valid unexpired Token.`
* **POST** - register/team - Register teams. `Headers - Your valid unexpired Token. Parameters - teamname, city, participants. (urlencoded)`
* **GET** - examiners/getAll - Get Examiners details. `Headers - Your valid unexpired Token.`
* **POST** - update/teamscore - Update the teamscore.
* **GET** - teams/getAll - Get all the teams and their details. 

