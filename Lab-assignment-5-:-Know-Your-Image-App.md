#  Know Your Image 
Creating Android Application using Android Studio, Clarify Api, Walmart Api.
Used wireframes for design.

The  Android app is named as know your image. The user selects an image from the phone gallery and will know about what all the things that image has in it. The app will display list of all the items in the image. This is shown using a list view. The second part uses walmart api. The user can select any item from the list view and search it on walmart. I have used okhttp library for making service calls. I have also used picasso library for fetching thumbnails from the network. 

### Wireframes: Page 1 
  
![First wiki pic](https://github.com/khushbukolhe/ASEdemo/blob/master/Lab%201/Documentation/myfirstwikipic.png)

### Wireframes: Page 2
![Sec wiki pic](https://github.com/khushbukolhe/ASEdemo/blob/master/Lab%201/Documentation/myfirstwikipic.png)

### Wireframes: Page 3:
![Third wiki pic](https://github.com/khushbukolhe/ASEdemo/blob/master/Lab%201/Documentation/myfirstwikipic.png)


### Home Page : (screen shot 1)
The home page consists of “Select Image” button . The image can be selected from the mobile gallery. On selection of a image the image is displayed on the page. On selection of image "Predict Image" button is display.

![First wiki pic](https://github.com/khushbukolhe/ASEdemo/blob/master/Lab%201/Documentation/myfirstwikipic.png)

### Home Page  (screen shot 2) : Selection from gallery
![fourth wiki pic](https://github.com/khushbukolhe/ASEdemo/blob/master/Lab%201/Documentation/myfirstwikipic.png)


### Home Page : (screen shot 3)
When the user selects  the image from the gallery, the selected image is shown on the page as shown in the screenshot below. User then clicks on the “Predict Image”, to know in detail about the image.At this he/she is navigated to the next page.

![fifth wiki pic](https://github.com/khushbukolhe/ASEdemo/blob/master/Lab%201/Documentation/myfirstwikipic.png)

### Image Detection page :
On this page, along with image predicted list of items in the  image is displayed into two columns. For this I have used a list view. The response from the api is in JSON format which is bind to the list view using custom adaptor which extends from base adaptor.  The first column is the items of the image and second column is the probability of those items in that image. 
![seventh wiki pic](https://github.com/khushbukolhe/ASEdemo/blob/master/Lab%201/Documentation/myfirstwikipic.png)

### Image Detection page : 

Now next the user will select the item of his/her choice from the list and search that item in walmart. When the user clicks on any of the item ,"search in walmart” button is enabled. On clicking this button he is navigated to the next page.

![sixth wiki](https://github.com/khushbukolhe/ASEdemo/blob/master/Lab%201/Documentation/Screen%20Shot%202017-08-26%20at%2011.13.05%20AM.png)

### Walmart product page: 
Once the user selects an item from the list on the previous page , on this page he/she will be shown the list of products  related to that in walmart. An image, product Id, original price ,discounted price , description of each item is shown. Here to show the thumbnail images picasso library is used.  

![eighth wiki pic](https://github.com/khushbukolhe/ASEdemo/blob/master/Lab%201/Documentation/myfirstwikipic.png)


The link to source code is:




