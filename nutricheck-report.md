
**Lab Report-3**

**Student 1:** Rahul Dhamerla – 16282037 
**Student-2:** Teja Devarapalli - 16282634

Assignment: 1.Create login and register pages and implement local storage functionality on the register page.A user needs to login to view the home page with part-2.

2.Create your own necessary keys (Nutritionix and IBM Watson text to speech API’s) to complete assignment.

3.Make an application using *url-1 to display following info: Calories and serving weight in grams.

4.Use Watson Text to speech API using url-2 to speak out the searched keyword.

We have created login and register pages for a user and implemented local storage functionality to retrieve the details of the users who registered on the application. Once the user register on Nutri Check application , he can access through Username and password provided while signup. After Sign in ,user can access the information like calories and serving weight in grams of any item. 

Requirements: -->Nodejs, Webstorm.

1. Install bootstrap to use bootstrap frameworks to prevent using Bootstrap links. Install Angular.

2. Commands needed to run in the console to install the above. npm install bootstrap, npm install @angularcli

**Introduction:** 

The Nutri Check application provides users the information about the calories and serving weight in grams for the food items.

Setting the things up to start building the project.

Installed bootstrap and	angular	in the project using NPM.
Created	a service called Hostservices to use the API services in the project.
Imported Httpclient class and created methods to use the API services

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/hostserviceservicets.PNG)

Created the necessary child components : login,register and search

Preparing the parent app.module.ts After creating the services and child components. Import	the components and Httpclientmodule Include components in the declarations,Modules in imports and services	in providers of	Ngmodule.

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/app%20module%20ts.PNG)

We used three child components to show the functionalities and mapped with them to parent component by router outlet.

To login to the application , user needs to enter the username and password and click on login button then submit() is triggered.The function of submit() is to verify the credentials to match with the ones in local storage used while register.Once the credentials are matched it will navigate to search page or else displays a popup stating invalid UserID and password.

If a new user try to access the application, he need to register and can sign in to the application.Once we click on sign Up button it will redirect to registration page as shown below. To SignUp few basic information has to be provided by user like full name,UserID and creating a password.After entering the basic details and click on submit button then report() is triggered.The function of report() method is to save the values into the local storage and then verifies whether the passwords match and displays registration successful popup if everything matches and then redirects to login page or else "Please fill the details and submit" message is displayed.

**Login component**
Here the signup button was linked to a register page to fill the signup details to store them in browser local storage.

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/login%20component%20html.PNG)
**Login.component.html**

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/login%20component%20ts.PNG)
**Login.component.ts**

**Registration component**
Once the details are provided, They get saved in the local storage.

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/register%20component%20html.PNG)
**registration.component.Html**

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/register%20component%20ts.PNG)
**registration.component.ts**

To check the local storage variable in the browser console.
click F12 to show the browser console --> application-->Local storage

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/local%20storage.PNG)
**Browser local storage**

On login with the stored variables, The application redirects to search component.

On submitting the search, the IBM speech to text gets activated and provides the voice output in the browser window for the search words

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/search%20component%20html.PNG)
**search.component.html**

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/search%20component%20ts.PNG)
**search.component.ts**

In the output,A text-to-speech search word is pronounced in the output and the item name ,calories and weight are displayed in the search window.

**Output:**

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/loginpage.PNG)
**login page**

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/registerpage.PNG)
**registration page**

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/searchpage.PNG)
**Search page**

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/nutriapp/master/project2/searchresult.PNG)
**Search result**
 
**References**
1. https://codepen.io/pens/
2. https://bootstrapmade.com/
3. https://www.tutorialspoint.com/

