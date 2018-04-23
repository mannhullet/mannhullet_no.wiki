# 1 - General
### 1.1 - Mannhullet's Web Group
Started in 2016, Mannhullet's Web Group aim to further develop mannhullet.no. It currently consists of students from Marin Technology in Trondheim, NTNU.

### 1.2 - Composition
Mannhullet.no is made using PHP with the MVC-framwork Zend Framework (version 1.0.12).  
Documentation: https://framework.zend.com/manual/1.12/en/learning.html  
It consist mainly of database work and safety that makes sure only those who have access to the site are allowed to see restricted content. All this is done through abstraction in the models. Most of the relevant files are located within the /application folder.

# 2 - Model-View-Controller (MVC)

### 2.1 - Formal description
Described of the MVC pattern in Sommerville (10th edition, chapter 6 - Architectural design):
Separates presentation and interaction from the system data. The system is structured into three logical components that interact with each other. The Model component manages the system data and associated operations on that data. The View component defines and manages how the data is presented to the user. The Controller component manages user interaction (e.g., key presses, mouse clicks, etc.) and passes these interactions to the View and the Model.  
[MVC is ..] Used when there are multiple ways to view and interact with data. Also used when the future requirements for interaction and presentation of data are unknown.  
[Advantages:] Allows the data to change independently of its representation and vice versa. Supports presentation of the same data in different ways, with changes made in one representation shown in all of them.  
[Disvantages:] May involve additional code and code complexity when the data model and interactions are simple.  

<img src="MVC-Sommerville-1.png" width="400">
<img src="MVC-Sommerville-2.png" width="400">

### 2.2 - Informal descrition
The controllers receive requests from the web browser, and choose which view to show and collect all the data that the view needs.  
If you want it explained like you're five; https://www.reddit.com/r/explainlikeimfive/comments/o4cpy/eli5_modelviewcontroller_mvc_software_architecture/  

# 3 - This project
In progress..

