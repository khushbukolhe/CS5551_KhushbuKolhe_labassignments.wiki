#  Employee Database Management Application

Khushbu Kolhe.

Class Id: 20

#### Objective
The main objective of this assignment is to develop a REST service for CRUD Operation in MongoDB. It uses NodeJS, Express, MongoDB HTML, CSS, AngularJS. The application uses knowledge search api for CRUD operation in Mongo DB. Focused on having good UI/UX.

Knowledge search graph Api : https://developer.walmartlabs.com/docs/read/Search_API
 
#### Description
The assignment is divided into two parts. 

Part 1: Use of  Knowledge Search Api to display the desired search results. The details are stored, retrieved, updated and deleted in MongoDB database.

Part 2: CRUD operations performed on Employee Database.The user enters the employee details such as Name , Last Name, Email Address, Position and Salary. The user can get the details of all the employee, enter a new employee details, edit or update the employee details and delete the employee details from the database.
# PART 1: Knowledge search Data Management.
 
###  Home Page
![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/_Homepage1.png)


### Home Page - Search Item

User enters the keyword in the text box and hits Search . On this data is displayed in the first form. Data includes the name of the searched product, description , an image and article body.  On click of "Save Data" button all the details are stored in MongoDB. In the below screenshot a new search for "Audi" is done.


![Sec wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/_EnterDetails.png)


### Home Page - Details stored in MongoDB

The saved details of the search are stored in MongoDB.

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/_MongoDb.png)

### Home Page - Read Details from MongoDB

After clicking the "Get Details" button the data from MongoDB table is retrieved and displayed to the user. The newly entered details along with the already existing details are displayed.

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/_GetDetails.png)

### Home Page - Delete Employee Details

The user selects the "ID" from the details shown and uses it in the “Delete from Datbase” section. On clicking the “Delete” button the product details for that “ID” is removed from the database. 

Before Deletion: For demo the details of the newly entered product "Audi" will be deleted.


![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/_BeforeDelete.png)

After Deletion:  On clicking the "Get Details" the entry is no more found in the database. 

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/_Afterdelete.png)

### Home Page - Update Employee Details

The user selects the ‘ID’ from the details shown to the user and adds further details to be edited for the product. On clicking the “Update” button the product details pertaining to the “ID” are updated in the database.

Before Update: In the update form there are some updates for the product "cars". Its name, description and AricleBody are updated.

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/_duringUpdate.png)

After Update: On clicking the "Get Details" the entry is seen updated. 

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%209/Documentation/_AfterUpdate.png)

# PART 2: Employee Database Management.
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




