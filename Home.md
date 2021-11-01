Welcome to the ICpMobile2 wiki!

CSEE 5590 Web/Mobile Programming ICP 9

ICP Group 21
Name: Sri Harsha Tipparaju
Email: htnfb@umsystem.edu
Name: Rithin Paul reddy
Email: rkp4b@umsystem.edu 


Lesson Overview:
Android is a mobile platform/OS that uses a modified version of the Linux kernel. It was initially developed by Android Inc., a firm later purchased by Google. It allows developers to write managed code in the Java language, controlling the device via Google-developed Java libraries. Today, we will
learn how to create, build, run, and debug an Android Studio program.

In Class Programming (ICP):
My Pizza: 
* Pizza ordering app. Understand the starter code for ordering coffee and make a simple mobile application to order a pizzawith the following requirements. 
* The main activity should look as below (make suitable changes for the pizzaordering app!). 
* Add two more options for the toppings.
* Create the 'ORDER' and 'SUMMARY' buttons beside each other.
* When clicked on the 'SUMMARY' button, the summary should display in a new activity in a List Viewv.When clicked on the 'GO TO ORDER' button, the screen should navigate back to the order screen.
* When clicked on the 'ORDER' button, the option to send an email with the summary of the order should be displayed as followsNote:Use Image, Button, Spinner, Checkbox, Radio Views, and Relative/Linear Layouts for completing the task. And include an appropriate icon for the appRefer to the example output: Don't limit yourself to given example screens, and you can be more creative.

Source Code:

In this ICP, we need to create a simple Pizza in Android application using Android Studio. The application consists of a different Bases and toppings and the user clicks based on his interest. Once the selection was done user have to give his name and click submit order button. Here I used recycler view to show the different toppings. On clicking the submit order button, it should navigate to the Order summary page.

This page shows all the details about the user selection along with the user details like name, base selected, and toppings selected. The price also will be displayed which depends on the type of the selection. for each base, it costs 5 $ and for each topping, it costs 1.5$.

We need to install JDK (Java Development Kit)and Android Studio software in order to complete this ICP. After installing Android Studio, I have an emulator for this ICP.

Created an order Activity that consists of .java and .xml files. This activity is used for the Order Page.
Once the customer is happy with the order he clicks confirm order button. When the customer clicks confirm submission the whole order summary will be shared with the restaurant through the email by opening the mail intent.

Subject, body, and receiver mails are already pre-fixed. once the mail is sent the order will be confirmed.  

App displays:

![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/1.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/2.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/3.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/4.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/5.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/6.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/7.png)

Code Snippets:






![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/8.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/9.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/10.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/11.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/12.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/13.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/14.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/15.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/16.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/17.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/18.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/19.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/20.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/21.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/22.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/23.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/24.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/25.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/26.png)
![](https://github.com/RithinPaul-Stack/ICpMobile2/blob/main/Screen%20Shots/27.png)

Source code Link: https://github.com/UMKC-APL-WebMobileProgramming/ICP9-RithinPaul-Stack
Video Report Link: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=b7e36529-519d-4edd-a0f9-add300887851
