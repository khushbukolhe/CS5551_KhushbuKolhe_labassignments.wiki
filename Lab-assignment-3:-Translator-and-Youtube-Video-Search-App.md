#  Translator and Youtube Video Search Application 
Designed wireframes, created webpages using front end technologies: HTML5, CSS3, AngularJS, AJAX, Bootstrap ,Java Script , Youtube api, Yandex Api for translate, Facebook and Google login using oath 2.0:

### Login Page Wireframe:- 

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%203/Documentation/KhushbuKolhe_LoginPage_WireFrames.png)

### Home Page Wireframe:-
![Second wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%203/Documentation/KhushbuKolhe_HomePage_WireFrames.png)

The web application will allow user to login using Facebook and Google accounts. It will translate the given phrase (in english) or word into any language selected from the dropdown box. The dropdown box has option for more than 50 languages which are loaded in the application using Yandex Api. The application also shows top three videos from youtube for a requested search using Youtube Data Api.

# Search&Translate App
### Main Page
This is users first page. At the center of the page user is provided with options to login using his Google app credentials or using Facebook credentials. 
![Third wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%203/Documentation/KhushbuKolhe_OAuthIndex.png)


### FaceBook Login:- Screenshot 1
On clicking “Continue with Facebook“ button a Facebook login pop up will appear asking users Facebook credentials. It might also ask the user to authorize the app incase if its the first time logging in. 
![Fourth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%203/Documentation/KhushbuKolhe_OAuthIndex_Facebook_Login.png)
 
### FaceBook Login: Screenshot 2
On entering the credentials, the user’s Facebook name and Facebook display picture will be displayed. At the same time a “HOME” button will be visible which will navigate the user to the main page. Once the user is logged in through Facebook, the logout button for Facebook will also be displayed. On clicking this button user will be logged out of the Facebook. User can logout of Facebook  or can continue with the app on clicking the Home Button.
![Fifth wiki](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%203/Documentation/KhushbuKolhe_OAuthIndex_FacebookLoggedIn.png)
                    
### Google Login: Screenshot 1
 On clicking the sign in with google button, a google login pop up will appear asking for account’s credentials.
![Sixth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%203/Documentation/KhushbuKolhe_OAuthIndex_GoogleLogin.png)

### Google Login: ScreenShot 2
On entering the credentials, the user’s gmail account name and display picture will be displayed. At the same time a “HOME” button will be visible which will navigate the user to the main page. Once the user is logged in through google accounts, the logout button for google account will also be displayed. On clicking this button user will be logged out of the account. User can logout of google account  or can continue with the app on clicking the Home Button. Since the logged in google user doesn't have a display picture set a default picture is shown hence the "K" which is initial character for the user.
![Eleventh wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%203/Documentation/KhushbuKolhe_OAuthIndex_GoogleLoggedIn.png)

### Google and FaceBook Logged in: 
User can login through both the accounts simultaneously. Log out buttons for both are displayed for individual logout workflows. Button for Home is enabled even if one of the account is logged in.  
![Twelfth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%203/Documentation/KhushbuKolhe_OAuthIndex_BothLoggedIn.png)

### Home page (Just after the user clicks on HOME button)
As the user logs into the home page, he will see a translator in the top section. On the left side there is an input text box and on right side there is the translated text box.
In between these two boxes there is a dropdown list to select a language . Next to the drop down list there is button which will translate the input text into selected language.
The lower section consists of video search for any desired video. For Home page two api’s used were yandex api and youtube data api. At the right side top corner there is a logout button which will navigate to the first page. 
![Seventh wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%203/Documentation/KhushbuKolhe_Translate.png)


### Home Page : Dropdown box
The user is given an option of more than 50 languages. 
![Eighth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%203/Documentation/KhushbuKolhe_Translate_DropDown.png)

### Home Page : Translate 
 Step1: Enter the text or phrase in the input box.
 Step2: Select the language from dropdown.
 Step3: Click on the translate button.
 The output will be displayed as shown in the screenshot.
![Ninth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%203/Documentation/KhushbuKolhe_Translate_Text.png)

### Home Page : Video Search
After entering the desired search in the video search box and clicking the button,user will be shown top three videos from the youtube list.
 ![Tenth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%203/Documentation/KhushbuKolhe_Translate_All.png)
