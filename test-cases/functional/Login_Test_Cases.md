# Login Test Cases

TC001 - Valid Login

TC002 - Invalid Password

TC003 - Empty Username

TC004 - Empty Password

# Login Test Cases

| TC ID | Test Scenario | Test Steps | Expected Result |
|--------|--------------|------------|----------------|
| TC001 | Valid Login | Enter valid username and password | User logs in successfully |
| TC002 | Invalid Password | Enter valid username and wrong password | Error message displayed |
| TC003 | Invalid Username | Enter wrong username | Error message displayed |
| TC004 | Empty Username | Leave username blank | Validation message shown |
| TC005 | Empty Password | Leave password blank | Validation message shown |
| TC006 | Both Fields Empty | Leave both fields blank | Validation message shown |
| TC007 | Password Hidden | Enter password | Password masked |
| TC008 | Remember Me | Select Remember Me option | User session remembered |
| TC009 | Logout | Click logout | User logged out |
| TC010 | Session Timeout | Stay inactive | User session expires |