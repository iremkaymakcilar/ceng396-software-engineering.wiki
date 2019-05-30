## Team Members:

* İrem Kaymakçılar     c1611036@student.cankaya.edu.tr
* Hümeyra Ünal         c1611060@student.cankaya.edu.tr
* Damla Ebru Parlak    c1511047@student.cankaya.edu.tr
* Berkay Ekebaş        c1611017@student.cankaya.edu.tr

## Table of Contents:

<li><a href="https://github.com/iremkaymakcilar/ceng396-software-engineering/wiki/Iteration-2:-Design#vision-statement">Vision Statement</a></li>

<li><a href="https://github.com/iremkaymakcilar/ceng396-software-engineering/wiki/Iteration-2:-Design#feature-list">Feature List</a></li>

<li><a href="https://github.com/iremkaymakcilar/ceng396-software-engineering/wiki/Iteration-2:-Design#domain-analysis">Domain Analysis</a></li>

<li><a href="https://github.com/iremkaymakcilar/ceng396-software-engineering/wiki/Iteration-2:-Design#uml">UML Use Case Diagram</a></li>

<li><a href="https://github.com/iremkaymakcilar/ceng396-software-engineering/wiki/Iteration-2:-Design#sketches">UI Sketches</a></li>

<li><a href="https://github.com/iremkaymakcilar/ceng396-software-engineering/wiki/Iteration-2:-Design#use-cases">Key Use Cases</a></li>

<li><a href="https://github.com/iremkaymakcilar/ceng396-software-engineering/wiki/Iteration-2:-Design#class-diagram">UML Class Diagram</a></li>

<li><a href="https://github.com/iremkaymakcilar/ceng396-software-engineering/wiki/Iteration-2:-Design#architecture">Architecture</a></li> 

<li><a href="https://github.com/iremkaymakcilar/ceng396-software-engineering/wiki/Iteration-2:-Design#code">Initial Code</a></li>

<h3 id="vision-statement">Vision Statement</h3>

Our aim is to create a mobile application for all university students but mostly the students with limited budget. The applications' main goal is selling and purchasing necessary goods for students needs in the process of their edicational life.
Most of the purchased materials are thrown aside without using properly. With this app, the seller will be able to sell goods that has remain unsold, and the students will be able to buy their needs for cheaper price.
Users who reached an agreement, meet in a prearranged common place and exchange the goods. The users can use message feature of the application to interract with each other. This way, the students in the same university will be in touch with one another.

<h3 id="feature-list">Feature List</h3>

* **Registration System** <ul>In registration system you have to fill some necessary informations to use this program, such as name, surname, school, faculty and school email. For safety, you must verify your email address.
</ul>

*  **Personalized Profile Page** <ul>User can easily create your personal profile.User can put your own photo.You must create a real name with the surname.These are important for buyers. If user you want to change your password, user can easily access the password section.The user can add a profile photo, change the password, and view some special options.</ul>

*  **Suggest System** <ul>Suggest systems' first aim is to show items which are recently uploaded to the app by students who are in the same university.</ul>

* **Filtering the search** <ul>The user can search for a specific item by filtering, in order to restrict their search for
certain properties of an item. For example the user can clarify the school of the sellers' or if the seller is open to exchange of items whether or not. </ul>

* **Adding new item** <ul>The user can add item to app with image of the product, its' information and description thus the purchaser can get some information before buying the product. </ul>

* **Messaging Panel** <ul>The seller and the purchaser can communicate each other through this panel and also the users can have information about the message sent date and time.<ul>

<h3 id="domain-analysis">Domain Analysis</h3>

Our application is an online shopping application especially developed for university students. These students can be from any university, faculty or department. While using this application, the users will be able to both buy and sell the necessary goods for their school and personal lives.Also, buying items sold by other students will be financially profitable for students who have a limited budget. By searching they will find what they're looking for among the specific categories (the type of item, exchangeable items , sellers’ school,etc.).Users will be able to skim over the newly added items and even bargain with the sellers via message panel.When they sign up they need to enter the required informations. With this information in mind, the application will show the products that are suitable for the user on the homepage.

<h3 id="uml">UML Use Case Diagram</h3>

<img src="https://user-images.githubusercontent.com/48918029/54955667-fe17bf00-4f5e-11e9-845b-022319243483.png" alt="">

<h3 id="sketches">UI Sketches</h3>

<img src="https://user-images.githubusercontent.com/38735984/54459940-2fcba180-4779-11e9-96a1-dce097efacaa.JPG" alt="">

<img src="https://user-images.githubusercontent.com/38735984/54459956-365a1900-4779-11e9-905b-789dd0b2d614.JPG" alt="">

<img src="https://user-images.githubusercontent.com/38735984/54459958-3823dc80-4779-11e9-91e7-44b57a2ff481.JPG" alt="">

<img src="https://user-images.githubusercontent.com/38735984/54459960-39550980-4779-11e9-9bce-3bd12d2b6d1e.JPG" alt="">

<img src="https://user-images.githubusercontent.com/38735984/54459963-3b1ecd00-4779-11e9-8599-20a07cb55dc4.JPG" alt="">

<img src="https://user-images.githubusercontent.com/38735984/54459966-3ce89080-4779-11e9-8461-287564e3d7d7.JPG" alt="">

<img src="https://user-images.githubusercontent.com/38735984/54459968-3e19bd80-4779-11e9-814e-b39da93cba99.JPG" alt="">


<h3 id="use-cases">Key Use Cases</h3>

**Record**
* User registers to the application
* User creater a new profile
* User can develop its profile
* User can edit or delete information

**Search**
* User enters search part
* User can use filtering for products
* User can find products more easily
* User can reach many detail about product
* Users can exchange products

**Message**
* User enters to the message part
* User speaks with the owner
* User can get detailed information about the product

**Product Upload**
* User must enter the product insertion section
* User should take photo of product
* User's photo should cover all  product
* User should avoid shadow, scratches or similar situations
* User should provide detailed information about the product

<h3 id="class-diagram">UML Class Diagram</h3>

<li><a href="http://tinypic.com?ref=5kk8w6" target="_blank"><img src="http://i67.tinypic.com/5kk8w6.png" border="0" alt="Image and video hosting by TinyPic"></a></li>

<h3 id="architecture">Architecture</h3>

In this project we planned to use ASP.NET. ASP.NET is an open-source server-side web application framework designed for web development to produce dynamic web pages. It was developed by Microsoft to allow programmers to build dynamic web sites, web applications and web services.
<h3>Backend : </h3>

* C#

<h3>Frontend: </h3>

* Visual Studio



<h3 id="code">Initial Code</h3>