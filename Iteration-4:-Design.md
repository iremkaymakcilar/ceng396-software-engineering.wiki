<h2>System Design Document (SDD)</h2>
<ol>
<li><b>Introduction</b>
<ol>
<li><b>Purpose of the system</b></li>
The purpose of this system is to create a mobile application for all university students to be able to buy or sell necessary equipments, notes, books etc. The purchaser will be able to buy needed materials for a reasonable price or exchange goods with each other.
<li><b>Design goals</b></li>
<ol>
<li><b>Usability</b></li>
●MinWin can be used in both mobile platforms (Android and IOS).<br>
●MinWin will be an understandable, fast and smooth application.<br>
<li><b>Reliability</b></li>
●We progressively test the MinWin codes during the development of the application. <br>
●After the MinWin application is completed, the users can test our application and they will be able to give us feedbacks.<br>
<li><b>Performance</b></li>
●The users can easily add new products, delete and edit their existing products. <br>
●The users will be able to add new informations to their profile, or remove any information that they want.<br> 
<li><b>Supportability</b></li>
●MinWin can run both in Android and IOS.<br>
●Any error detected by the user can be reported to developers using the report system.<br>
<li><b>Implementation</b></li>
●MinWin application is implemented by Dart programming language.<br>
●Dart programming language can be executable by using an Android.<br>
<li><b>Interface</b></li>
●We will use Android Studios' default settings for designing the master page.
<li><b>Packaging</b></li>
●The packages that we will using, are in Android Studio which is in version 3.3.2. Flutter for Windows 1.2.1 version.
<li><b>Legal</b></li>
●Users need to accept Google Developer Distribution Agreement and Apple Developer Distribution Agreement for uploading our application in these platforms.
</ol>
<li><b>Definitions, acronyms, and abbreviations</b></li>
<b>Sign Up:</b> The user will be able to create a profile for selling or buying necessary products.<br>
<b>Log In:</b> The user will be able to enter the application with an account which was created before.<br>
<b>Home Page:</b> In the home page the user will be able to see recently added produtcs that are closer to user as in same university or same city.<br>
<b>Profile:</b> The user will be able to create a profile or edit the profile that is already created.<br>
<b>Message:</b> The users can communicate with each other about anything.<br>
<li><b>References</b></li>
<a href="https://www.youtube.com/watch?v=5rtujDjt50I&list=PLlxmoA0rQ-LyHW9voBdNo4gEEIh0SjG-q" target="_blank">Dart Tutorial</a><br>
<a href="https://flutter.dev/docs/development/ui/widgets" target="_blank">Flutters' Official Documentation</a><br>
<a href="https://www.udemy.com/learn-flutter-dart-to-build-ios-android-apps/" target="_blank">Flutter Tutorial in Udemy I</a><br>
<a href="https://www.udemy.com/flutter-dart-the-complete-flutter-app-development-course/" target="_blank">Flutter Tutorial in Udemy II</a><br>
<a href="https://www.udemy.com/dart-and-flutter-the-complete-developers-guide/" target="_blank">Flutter Tutorial in Udemy III</a><br>
<li><b>Overview</b></li>
●MinWin is an application for students to use.<br>
●Main goal of the application is to help students to sell or buy materials they needed.
</ol>
</li>
<li><b>Current software architecture</b></li>
The goal of our application is to help users to sell or buy materials they needed. There are several platforms such as adding product, editting product, creating profile, editing profile, searching product etc. Also in the home page the registered users can see recommended products that was added by other users that are near to the searching user. 
<li><b>Proposed software architecture</b></li>
<ol>
<li><b>Overview</b></li>
  In this section we describe the requirements of the distinct proposed software architecture such as subsystem decomposition, persistent data management, global software control, access control and security for user etc. also we mentioned about basics of the program.
<li><b>Subsystem decomposition</b></li>
<img src="http://i66.tinypic.com/6qwnle.png" border="0" alt="Image and video hosting by TinyPic">
<ol>
<li>


 INTERFACE:
	Interface for the application differs for user types.For the common users, they will be able to register to system
	login to the system, view items as well as add new items, view notifications and messages.For the admin, he/she will see the reports regarding to new additions to the system, and will be able to do everything that users can.  
 
*  MinWinUSER
*  MinWinADMIN

	
</li>
<li>
 APPLICATION:
	Application Server contains the main application logic and handles all application operations between users and database.

*  Admin Management:Manages admin information
*  User Management:Manages user information.
*  Item Management:For adding, removing and viewing items
*  Chat Management:To send and receive messages
*  Notifications
</li>
<li>
 STORAGE:
	It stores all necessary data such as users' information, chats' history, added items informations.

*  UserStorage
*  ItemStorage
*  ChatHistoryStorage
</li>
</ol>
<li><b>Hardware/software mapping</b></li>
● The application will be designed for both Android and IOS platforms. We will use Dart programming language for backend, Flutter  framework for frontend.
<li><b>Persistent data management</b></li>
MinWin stores three type of objects.<br>
● First of all the users information that includes private and public information 
which is the information that the user enters into the system at first. Other than the user only admin can see these. This
data set needs to be well defined, it can be changed later on but frequent changes should be avoided and managed by USERMANAGEMENT.<br>
● Secondly all the items' information that are created later on by the users when adding new item to the system this set is managed by ITEMMANAGEMENT.<br>
● Lastly message box that are created if someone want to send message to someone and we stored this data in our database. This situation is controlled by MESSAGEMANAGEMENT.<br>
To store these data sets we decided to use a database system. Using database allows us to perform complex queries on data sets and provide more flexibility. Admin will be able to handle data storage problems.<br>
<li><b>Access control and security</b></li>
● There are no security issues in this application. We are keeping personal informations of users private.
<img src="https://user-images.githubusercontent.com/38735984/56577440-b32bae80-65d3-11e9-940b-8967881973af.png">
<li><b>Global software control</b></li>
● The following section will describe the software control implementation. Control flow is not distributed within Minwin system. This means that there is one control. Control Servers request a input like create a account and wait for it then resumes control.When it arrives to server after approved the (cloud)server create a place for new user.This request have to pass some gate to be an approved request. Gate means some obstacle which we included in the server system such as at least one email could be in the system for one user or every necessary data inputed correctly. Other users cannot use same email for create account.
<li><b>Boundary conditions</b></li>
●Boundary conditions  is important for to descibe how the whole system can be started, what services have to be initializes first.
Firstly,the server  should run. If a users register to  the application, the profile is created for users. After,users login to their profile and they start to buying or selling their equipments.
</ol>
</li>
<li><b>Subsystem services</b></li>
●<b>Services of Mobile Application:</b>
The main purpose of mobile application is that it provides the basic functions like creating a new user , management services etc.<br>
●<b>Services of Network:</b> 
The purpose of network is that provides creating platform for subsytems to communicate each other. We need that communication for users can reach or manage their data.
<br>
●<b>Services of User Interface and Data Storage:</b> 
The purpose of the user interface and data storage is  getting contact with the user by displaying information which is provided by other subsystems and by procesing user information which is inputed the system by user and altering data if necessary. Users can manage and display the data in application .Data storages' purpose is store all information which belongs to user and to systems.
</ol>
<ul>
<li><b>Glossary</b></li>
</ul>