#  Employee Database Management Application

Khushbu Kolhe.

Class Id: 20

#### Objective
The main objective of this assignment is to develop A REST service for CRUD Operation in MongoDB.It uses NodeJS, Express, MongoDB HTML, CSS, AngularJS. The application consists of four form on a single page which have different functionality such as enter new employee details, update Employee Data, delete employee data and get the list of all the employees in database.
 
#### Description
The assignment is CRUD operations performed on Employee Database.The user enters the employee details such as Name , Last Name, Email Address, Position and Salary. The user can get the details of all the employee, enter a new employee details, edit or update the employee details and delete the employee details from the database.
Focused on having good UI/UX.

###  Home Page
![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/HomePage.png)


### Home Page - Add Employee Details

User enters details of the employee in the provided input form and hits “Save Data”. On click of this button details are stored in MongoDB. Here a new user name Sia Clark is entered in the employee database.


![Sec wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/EnterDetails.png)


### Home Page - Employee Details in MongoDB

The saved details of the employee are stored in MongoDB.

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/MongoDbDatabase.png)

### Home Page - Read Employee Details

After clicking the "Get Details" button the data from MongoDB table is retrieved and displayed to the user. The new user along with the already existing user is displayed.

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/AfterEntry.png)

### Home Page - Delete Employee Details

The user selects the "ID" from the details shown to the user and uses it in the “Delete Employee” section. On clicking the “Delete” button the user for that “ID” is removed from the database. 

Before Deletion: For demo the details of the new user " Sia Clark " will be deleted.


![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/BeforeDelete.png)

After Deletion:  On clicking the "Get Details" the entry is no more found in the database. 

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/AfterDelete.png)

### Home Page - Update Employee Details

The user selects the ‘ID’ from the details shown to the user and adds further details to be edited for the User. On clicking the “Update” button the user’s details pertaining to the “ID” are updated in the database.

Before Update: In the update form there are some updates for the user " John Kim". His first name , email and salary are updated.

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/UpdateDetails.png)

After Update: On clicking the "Get Details" the entry is updated. 

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/AfterUpdates.png)



The link to source code is:
https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/tree/master/Lab%209/Source




