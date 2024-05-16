# Installation 
To install our project we provide several different options such as:
- Dockerfile Image
- Windows .bat scripts for Building and Starting the app
- Linux .sh scripts for Building and Starting the app

## Dockerfile Image
Docker file image is the fastest way to get the project working as it builds and runs the application in its own environment with just one command,
To correctly run a docker Image you first need to have [Docker](https://www.docker.com) installed on your system, and alongside make sure you also have the most up-to-date stripe-cli image also downloaded on docker.

When Docker is correctly installed, you can then open the terminal at the directory root folder (team-project-team-34), and execute the following command in the terminal
`docker-compose up --build`

This will launch  docker container and at the same time both run the Flask application and host it locally as well as launch the stripe listening webhook for stripe events.

## Windows .Bat Files
For Windows pc we have included two scripts which will create a python virtual environment and install all dependencies inside that virtual environment
- setup.bat - This Creates the Python Environment 'venv' and installs all dependencies
- app_start.bat - This Launches both the Stripe Web-Hook in a new terminal as well as the Flask App server for the web-app.

## Both of these methods lead to the server being hosted on local host,
## To access the site we need to go to [http://127.0.0.1:5000](http://127.0.0.1:5000)

# Deployment
We have also deployed our application using [fly.io](https://fly.io), due to the sites limitations we were not able to use docker-compose only Dockerfile, which sadly led us to have limited features on the deployed site, mainly you could not subscribe or change your subscriptions to a different one since the Stripe Web-Hook could not be run. We still decided to keep the deployed site on as it allows us to view the site on Mobile, as well as interact using already made accounts, add posts and comment on them.

If you want to deploy your own version of this web-app using [fly.io](https://fly.io), you need register on the site and follow their deployment instructions.

## To access our deployed site please go to [https://route-tracker.fly.dev](https://route-tracker.fly.dev) on a mobile device or a web-browser.
Here are a list of premade accounts that you are able to log in into.
Bogdan , Joshua , Charlotte , Alonso , Joseph , Cath 

All passwords for the deployed site are: 123

