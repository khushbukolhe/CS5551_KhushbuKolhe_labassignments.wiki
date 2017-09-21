#  Barcode Detector Application 
Creating Android Application using Android Studio, Barcode Detector API , Facebook Sign In api for OAuth login:

This Android app is Barcode Detector app . The user selects an image from the phone gallery and can get the code of that particular barcode. At the time of registration users information such as username, email and password are collected and stored using SharedPreferences and are accessed while authentication on the login page.This allows users to return back to the app and login without registering again and again. A cheap alternative for using databased for login credentials for now. 

### Login Page : 
 As soon as app starts, login page will be displayed. If user is a first time user then he/she has to register first by clicking on the “No Account? Register.”. Or else user can choose to login using facebook account. If user already has a user name then user can login using the credentials. 

![A wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%204/Documentation/KhushbuKolhe_BarcodeDetector_LoginCleared.png)

![B wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%204/Documentation/KhushbuKolhe_BarcodeDetector_LoginScreen.png)

### Login Page : Facebook OAuth Login
The user can login using Facebook . After login the user is navigated to the Barcode Detector activity screen.

![FBLogin wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%204/Documentation/KhushbuKolhe_BarcodeDetector_FBLogin1.png)

### Login Page : Facebook OAuth Logout
The user can logout using Facebook . To logout the user has to come back to the main page and can log out of the Facebook.

![FBLogut wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%204/Documentation/KhushbuKolhe_BarcodeDetector_FBLogout.png)

### Registration/Sign up Page:
If user selects to create an account he is then directed to registration page. On entering all the details, user info is saved using shared preferences.  Once the user is done with registration , he is then directed to login page and on entering the credentials he is directed to the main page.
![Reg wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%204/Documentation/KhushbuKolhe_BarcodeDetector_RegScreen.png)


### Registration page: (screen shot 2)
If the user doesn’t enter the correct password both  at places an error message pops up. 
![RegBad wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%204/Documentation/KhushbuKolhe_BarcodeDetector_RegScreenPassMismatch.png)


### Main Page:
The main page is for barcode detector 
![BarCDMain wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%204/Documentation/KhushbuKolhe_BarcodeDetector_BarcodeDetectionScreen.png)

  
### Main Page: : Selection from the gallery
On selecting the gallery button user first selects the barcode image to be scanned. The gallery buttons gets all the pictures from the gallery and user selects the desired picture.
![Media1 wiki](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%204/Documentation/KhushbuKolhe_BarcodeDetector_MediaSelectionMenu.png)
![Media2 wiki](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%204/Documentation/KhushbuKolhe_BarcodeDetector_MediaSelection.png)
                    
### Main page: Image of QR Code is displayed.
The image appears on the screen as shown below.

![ImageSelection wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%204/Documentation/KhushbuKolhe_BarcodeDetector_2DImageSelected.png)

### Main Page: Output of Detection on QR
The user then have to click on the detect button to know the barcode. Based on the 2D or 1D , the code for barcode is detected and displayed in the textview below the image. User gets code and can search for it in google.

![DetectionOutput wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%204/Documentation/KhushbuKolhe_BarcodeDetector_2DQRCode.png)


### Main page : Image of 1D Code is displayed.
![Image2 wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%204/Documentation/KhushbuKolhe_BarcodeDetector_1DBarcode.png)

On click on the LOGOUT button the Barcode Detector Activity screen is dismissed navigating the user to the Main Login page. If the user is logged in using FB he gets a chance to logout from the Login page.
