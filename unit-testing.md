Pytest was used to create unit tests during the development of the project.                            
All the unit tests can be found in team-project-team-34\ProjectFolder\app\tests.

Most of the unit tests used some variation of the following to simulate the use of a real user:
```python
user = models.UserTable(username="test_user",  is_admin= True)
db.session.add(user)
db.session.commit()
with client.session_transaction() as session:
     session['user_id'] = user.id
     session["is_admin"] = True
     .... TEST THE FUNCIONALITY 
```

The unit tests will run every time we run the app but if we want to check the results of running the test we need to use the command "pytest"
 
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-34/assets/119955029/725cb29c-67b9-4abc-9345-d8055a8d3346)


following a more agile approach, tests for every new feature were added as soon as these features were implemented. After the implementation of each feature, the developer would run the "pytest" command to ensure there are no bugs in any of the previously implemented features 

