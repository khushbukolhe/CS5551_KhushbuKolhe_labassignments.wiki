#  Traffic Application 
Designing wireframes, creating webpages using front end technologies: HTML5, CSS3, AngularJS, AJAX, Bootstrap and Traffic API:

### Login Wireframe:-

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/WireFrames/LoginPage_WireFrames.png)

### Registration/Sign up Wireframe:-
![Second wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/WireFrames/RegistrationPage_Wireframes.png)


### Homepage Wireframe:-
![Third wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/WireFrames/HomePage_Wireframes.png)


### Main Page Wireframe:-
![Fourth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/WireFrames/MainPage_Wireframes.png)



The web application tells the traffic about a location selected and shows it on the map.
 
# Traffic App  
### Main Page:
This is the users first page. On top right corner of the site there are two buttons Login and Registration. On selection of any button user is navigated to the respective pages. The rest of the page consists of HTML5 media controls like mp4 video, youtube video, audio.
![Fifth wiki](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/TrafficWebApp/KhushbuKolhe-TrafficAppScreen_MainPage.png)
                    
### Login page:
The username and password here is mandatory and is checked by angularjs validation. After logging in the user is routed to the home page displaying the map. The user credentials like username and time stamp are saved in the localstorage of the browser allowing the user to read it again. 
![Sixth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/TrafficWebApp/KhushbuKolhe-TrafficApp_LoginPage.png)

### Registration page:
This page collects user's username, password, email, etc details. This page is also validated using angularjs validation. After registering the user is automatically logged in and redirected to home page. 
![Eleventh wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/TrafficWebApp/KhushbuKolhe-TrafficApp_RegistrationPage.png)

### Home page(Just after the user logs in) -Screenshot 1
As the user logs in the ,users current location with its traffic condition is shown.
![Seventh wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/TrafficWebApp/KhushbuKolhe-TrafficApp_HomePage1.png)


### Home Page-Screenshot 2 : Autocomplete
Text box has autocomplete feature and on selection of a location, the map is centered to that location. traffic information of that location can be checked on the map here.  
![Eighth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/TrafficWebApp/KhushbuKolhe-TrafficApp_HomePage_AutoComplete.png)

### Home Page-Screenshot 3 :Incidents
 On checking the checkbox for incidents any incidents in that area are plotted on the map. The incidents are shown using a warning indicator. On clicking on any incident, a brief description of the incident is shown.
![Ninth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/TrafficWebApp/KhushbuKolhe-TrafficApp_HomePage_Incidents.png)

### Home Page-Screenshot 4 :Incident Info
A small popup on the incident displays the description of the incident as returned by the Traffic API. 
 ![Tenth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/TrafficWebApp/KhushbuKolhe-TrafficApp_HomePage_IncidentDescription.png)


# JSLint

### Screenshot 1: HomeController.js
![Twelth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/JSLint/HomeController_JSLINT.png)

### Screenshot 2:LoginController.js
![Thirteenth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/JSLint/LoginController_JSLINT.png)


### Screenshot 3:RegistrationController.js
![Fourteenth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/JSLint/RegistrationController_JSLINT.png)


### Screenshot 4:TrafficApp.js![Fifteenth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab2/Documentation/JSLint/TrafficAppMainController_JSLINT.png)



