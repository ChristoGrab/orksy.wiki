## Instructions on how to run this website locally
- Clone the repository to a local repo

-In the root directory, run the following installs:
```
pipenv lock -r > requirements.txt
```

-In the "react-app" directory, run the following installs:
```
npm install
```
-Create a .env file in the root of your backend directory to replicate the env.example file. 

-In the root directory, after completing all the installs, run the following commands:
```
pipenv shell
pipenv run flask run
```

-In the "react-app" directory, after completing all the installs, run the following command: 
```
npm start
```

-The website will not function unless BOTH root-directory(backend) and react-app(frontend) are both running at the same time. 