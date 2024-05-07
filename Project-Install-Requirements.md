## Libraries needed to correctly run flask and the web-server

### Run `pip install [module]`:
- flask
- flask-login
- flask-mail
- flask-sqlalchemy
- flask-migrate
- flask-whooshalchemy
- flask-wtf
- flask-babel
- coverage
- flask-admin
- flask-email-verificator
- gpxpy
- pytest

## Install Instructions
In your python-virtual-environment create a bin folder, navigate to that folder using cmd or powershell, 
install each one using the command 'pip install x' where x is the name of the library. 
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-34/assets/123946461/6074a225-ad68-4d7d-9fcf-5b83db57b570)

## Installing Stripe

To Install STRIPE we need to navigate to the flask environment folder.
First we need to install Scoop which will enable us to download the Stripe Library, 
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-34/assets/123946461/7c078505-db2d-4ef3-a774-474083d288ed),
text version(ctrl+c):

set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression


after this is working we can then Install Stripe using 

![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-34/assets/123946461/498f1d15-8663-4d43-b373-53606f526cf9)

text version(ctrl+c):

scoop bucket add stripe https://github.com/stripe/scoop-stripe-cli.git

scoop install stripe

when that is installed correctly, we have to login to our stripe session, using the command `stripe login` using the username `bogdanmichon14@gmail.com`
and password 'SoftwareProject'.

After the link is correctly setup between, the stripe site and the cmd the last step is to `pip install stripe` in the flask virtual environment

## Making a webhook Listen out for STRIPE
In a new terminal/PowerShell write this command:
`stripe listen --forward-to 127.0.0.1:5000/stripe_webhook`
after this is run a new connection should get established

