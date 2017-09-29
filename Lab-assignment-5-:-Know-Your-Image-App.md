

#  Know Your Image 

Khushbu Kolhe.

***

Class Id: 20

Created Android Application using Android Studio, Clarifai API, Walmart Search API.
Used wireframes for design.

The  Android app is named "Know Your Image". The user selects an image from the phone gallery and will know about what all the things that image has in it. The app will display list of all the items in the image with their probabilities. This is shown using a list view. The second part uses Walmart Search API. The user can select any item from the list view and search it on Walmart. I have used okhttp library for making service calls. I have also used picasso library for fetching thumbnails from the network. 

API's Used: 
1) Clarifai API using general model : https://www.clarifai.com/models/general-image-recognition-model/aaa03c23b3724a16a56b629203edc62c
2) Walmart Search API : https://developer.walmartlabs.com/docs/read/Search_API

### Wireframes: Page 1 
  
![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%205/Documentations/Wireframes_HomePage.png)

### Wireframes: Page 2
![Sec wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%205/Documentations/Wireframes_PredictClarifyPage.png)

### Wireframes: Page 3:
![Third wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%205/Documentations/Wireframes_WalmartListPage.png)


### Home Page : (screen shot 1)
The home page consists of “Select Image” button . The image can be selected from the mobile gallery. On selection of an image, the image is displayed on the page in an ImageView. On selection of image "Predict Items" button is displayed.

![First wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%205/Documentations/KhushbuKolhe_Tutorial5_HomePage.png)

### Home Page  (screen shot 2) : Selection from gallery
![fourth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%205/Documentations/KhushbuKolhe_Tutorial4_HomePage_GalleryBtnClick.png)

![fourthh wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%205/Documentations/KhushbuKolhe_Tutorial4_HomePage_InTheGallery.png)


### Home Page : (screen shot 3)
When the user selects  the image from the gallery, the selected image is shown on the page as shown in the screenshot below.At this time "Predict Items" button is visible. User then clicks on the “Predict Items”, to know in detail about the image. At this he/she is navigated to the next page.

![fifth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%205/Documentations/KhushbuKolhe_Tutorial4_HomePage_AfterImageSelection.png)

### Image Detection page :
On this page, along with image, a predicted list of items in the  image is displayed along with its probability into two columns. For this I have used a list view. The response from the Clarifai API is in JSON format which I bind to the list view using custom adaptor which extends from base adaptor.  The first column is the items of the image and second column is the probability of those items in that image. 

![seventh wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%205/Documentations/KhushbuKolhe_Tutorial4_PredictPage.png)

### Image Detection page : 

Now next the user will select the item of his/her choice from the list and search that item at Walmart. When the user clicks on any of the item ,"Search in Walmart” button is enabled. On clicking this button the user is navigated to the next page.

![sixth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%205/Documentations/KhushbuKolhe_Tutorial4_PredicPage_ItemSelected.png)

### Walmart product page: 
Once the user selects an item from the list on the previous page, on this page he/she will be shown the list of products related to the selected search string at Walmart. An image, product Id, original price ,discounted price and description of each item is shown. Here to show the thumbnail images I have used the picasso library.  

![eighth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%205/Documentations/KhushbuKolhe_Tutorial4_WalmartListPage1.png)

![ninth wiki pic](https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/blob/master/Lab%205/Documentations/KhushbuKolhe_Tutorial4_WalmartListPage2.png)


The link to source code is:
https://github.com/khushbukolhe/CS5551_KhushbuKolhe_labassignments/tree/master/Lab%205/Source




