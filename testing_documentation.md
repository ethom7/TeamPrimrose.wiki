# Testing Documentation

##Admin Tool Testing 

**Test Case #** | **Requirement Tested** | **Rationale** | **Input(s)** | **Expected Outputs** | **Passed** 
--- | --- | --- | --- | --- | --- | 
1 | 1.0.0 & 1.3.0 | givenName is used to generate username.  Must be at least 8 letters long, with 2 from the first name and 6 from the last.  Test file contains "Brent Edmund Ho" last name less than 6 and first name plus last name less than 8.  Also contains "Li Shakita Piermatteo" where first name is not long enough | 500 entry .csv file as described to the left | Error free operation with username generated properly.  End message should result in "Users/employees have been added to the database" | Yes |
2 | 1.0.0 & 1.3.0 | Stress testing MongoDB and program execution time with gradually more entries per .csv file | 5000 entry .csv file as described above | Error free operation with username generated properly.  End message should result in "Users/employees have been added to the database" | Yes, program execution time in 523 seconds
3 | 1.0.0 & 1.3.0 | Stress testing MongoDB and program execution time with gradually more entries per .csv file | 150000 entry .csv file as described above | Error free operation with username generated properly.  End message should result in "Users/employees have been added to the database" | Yes, program execution time in 14861 seconds

##Inventory Service Testing


**Test Case #** | **Requirement Tested** | **Rationale** | **Input(s)** | **Expected Outputs** | **Passed** 
--- | --- | --- | --- | --- | --- | 
4 | 4.4.0 | Testing the POST command for inventory, employees can update inventory for locations which they have been authorized for | _id 122 proudctNumber ABC122 itemDescription The Black Chair. Kind of cozy. itemCost 45.95 itemPrice 99.94 itemCount 8500 URL:  http://localhost:8080/inventory/inventoryResources/create | Inventory 122 created | Yes
5 | 4.4.0 | Testing the DELETE command for inventory management | URL: http://localhost:8080/inventory/inventoryResources/delete/120 | Inventory item 120 has been deleted | Yes
6 | 4.4.0 | Testing the GET command for inventory management, requesting plain text | URL: http://localhost:8080/inventory/inventoryResources/plain | [Inventory : {id : 125, productNumber : ABC125, itemDescription : The Grey Chair. Super cozy., itemCost : 45.99, itemPrice : 109.95, itemCount : 2500 }, Inventory : {id : 126, productNumber : ABC126, itemDescription : The Grey Chair. Super cozy., itemCost : 45.99, itemPrice : 109.95, itemCount : 2500 }, Inventory : {id : 124, productNumber : ABC124, itemDescription : The Grey Chair. Super cozy., itemCost : 45.99, itemPrice : 109.95, itemCount : 2500 }, Inventory : {id : 123, productNumber : ABC123, itemDescription : The Grey Chair. Super cozy., itemCost : 45.99, itemPrice : 109.95, itemCount : 2500 }] | Yes
7 | 4.4.0 | Testing the GET command for inventory management, requesting JSON data | URL: http://localhost:8080/inventory/inventoryResources/json/123 | {id: 123 _id: null productNumber: “ABC123” itemDescription: “The Grey Chair. Super Cozy” itemCost: 45.99 itemPrice: 109.95 itemCount: 2500 } | Yes
8 | 4.4.0 | Testing the GET command for inventory management, requesting JSON data for invalid id | URL: http://localhost:8080/inventory/inventoryResources/json/128 | 128 is a bad ID. | Yes
9 | 4.4.0 | Testing the PUT command for inventory management | id 123 productNumber ABC123 itemDescription The Grey Chair. Extremely cozy. itemCost 4.99 itemPrice 108.95 itemCount 12353 | Update has been made | Yes


##Client Testing 

**Test Case #** | **Requirement Tested** | **Rationale** | **Input(s)** | **Expected Outputs** | **Passed** 
--- | --- | --- | --- | --- | --- | 
10 | 2.0.0 & 4.1.0 | Created user should be able to log into the application | Username: dapumpki Password: TeamPrimrose@2 | User dapumpki has been successfully logged in | Yes


##User Service Teseting

**Test Case #** | **Requirement Tested** | **Rationale** | **Input(s)** | **Expected Outputs** | **Passed** 
--- | --- | --- | --- | --- | --- | 
11 | 4.2.0 & 4.4.0 | Testing the POST command | id 123456 givenName Oliver Thompson password TeamPrimrose!1 verificationPassword TeamPrimrose!1 URL: http://localhost:8080/user/userResources/create | User 123456 created | Yes
12 |  4.2.0 & 4.4.0 | Testing the POST command | id 12345 givenName Evan Thompson password TeamPrimrose@2 verificationPassword TeamPrimrose@2 URL: http://localhost:8080/user/userResources/create | User 12345 created | Yes
13 |  4.2.0 & 4.4.0 | Testing the POST command | id 123 givenName Amanda Thompson password TeamPrimrose#3 verificationPassword TeamPrimrose#3 URL: http://localhost:8080/user/userResources/create | User 123 created | Yes
14 |  4.2.0 & 4.4.0 | Testing the GET command, requesting plain text | URL: http://localhost:8080/user/userResources/plain | [User :  {id : 123456, givenName : Oliver Thompson, userName : olthomps, password : $2a$10$vg9nHOlyXmr6jZs6AuTgmuiwNGPm.gqVgCJdmf.QxQLi5ZU0fI1zO, emailAddress : olthomps@companya.com, passwordExpiration : Sun Jan 01 16:49:46 CST 2017, activeUser=true }, User : {id : 12345, givenName : Evan Thompson, userName : evthomps, password : $2a$10$n5acgp53Euo3ByyauiMBquwfSyYAFVvar4mJOAiRIumFg4oGma3dq, emailAddress : evthomps@companya.com, passwordExpiration : Sun Jan 01 16:49:46 CST 2017, activeUser=true }, User : {id : 123, givenName : Amanda Thompson, userName : amthomps, password : $2a$10$PeZO9BTiyhmjoFregRg1G.zPquqqYhLg3kD0JNhqsvb2XNi2UD5fa, emailAddress : amthomps@companya.com, passwordExpiration : Sun Jan 01 16:49:46 CST 2017, activeUser=true }] | Yes
15 |  4.2.0 & 4.4.0 | Testing the GET command, requesting JSON data | URL: http://localhost:8080/user/userResources/json | [3] 0:  {id: 123456 _id: null givenName: "Oliver Thompson" userName: "olthomps" password:  "$2a$10$vg9nHOlyXmr6jZs6AuTgmuiwNGPm.gqVgCJdmf.QxQLi5ZU0fI1zO" emailAddress: "olthomps@companya.com" passwordExpiration: 1483311017631 activeUser: true } - 1:  {id: 12345 _id: null givenName: "Evan Thompson" userName: "evthomps" password: "$2a$10$n5acgp53Euo3ByyauiMBquwfSyYAFVvar4mJOAiRIumFg4oGma3dq" emailAddress: evthomps@companya.com" passwordExpiration: 1483311017631 activeUser: true } - 2:  {id: 123 _id: null givenName: "Amanda Thompson" userName: "amthomps" password: "$2a$10$PeZO9BTiyhmjoFregRg1G.zPquqqYhLg3kD0JNhqsvb2XNi2UD5fa" emailAddress: amthomps@companya.com" passwordExpiration: 1483311017631 activeUser: true } | Yes 
16 |  4.2.0 & 4.4.0 | Testing the GET command, requesting JSON | URL: http://localhost:8080/user/userResources/json/123 | {id: 123 _id: null givenName: "Amanda Thompson" userName: "amthomps" password: "$2a$10$PeZO9BTiyhmjoFregRg1G.zPquqqYhLg3kD0JNhqsvb2XNi2UD5fa" emailAddress: "amthomps@companya.com"  passwordExpiration: 1483311041296 activeUser: true } | Yes 
17 |  4.2.0 & 4.4.0 | Testing the PUT command | id 123  username amthomps password TeamPrimrose$4 verificationPassword TeamPrimrose$4 activeUser true URL: http://localhost:8080/user/userResources/update | Update has been made | Yes
18 |  4.2.0 & 4.4.0 | Testing the DELETE command | URL: http://localhost:8080/user/userResources/delete/123 | User 123 has been deleted | Yes


