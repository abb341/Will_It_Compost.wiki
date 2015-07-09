##Objective
Is It Compostable? is an app to facilitate the process of composting. It makes composting a simple process, so that people don't shy away from doing the right thing.

##Audience
This app is targeting people from English speaking countries, aged 8 and older, who care about the environment, and often run into compost bins. It is targeting people who have just finished or are about to finish their breakfast, lunch, or dinner. 

##Experience
Two friends are eating out for lunch. When they finish, they get up to throw away their food and are encountered with a situation. Not only is there a trash can but there is also a compost bin as well. They then pull out the Is It Compostable? app and determine which items are compostable and which are not. Now, they will have learned something new for the future and they will have done something good for the environment.

##Technical
###External Services
Parse API, Facebook API
###Screens
Start at the title screen. The title screen shows the title of the app and a label that says "Tap anywhere to continue." Tap anywhere to continue on to the tab bar controller. The tab bar controller holds the search screen and the settings screen. The Search Screen is a tableview showing images of items along with their names and a yes or no answer to whether they are compostable. There is also a search bar at the top so that the user can search for items. The settings screen has 5 buttons. The Why Compost? button leads you to a screen that tells the user about why composting is important. The About button leads you to a screen that tells the user about the app and the developer. The Credits button leads to a screen that gives credit to the sources who created some of the images and icons that were used. The Rate and Share button allows the user to rate the app and share it with friends. The remove ads button prompts the user to make an in app purchase of $0.99 to remove ads.
###View/View Controllers/Classes
Title Screen View Controller, Search View Controller, Settings View Controller, Why Compost View Controller, About View Controller

Rate and Share Pop Up View, Remove Ads Pop Up View

Classes: Item, ItemTableViewCell
###Data Models
Item: productName (String), imageFile (PFFile), isCompostable (String)

##MVP Milestones
Week 4
-50 Items Listed in Database
-Complete Why Compost? Screen
-Complete About Screen
-Remove Item Display View Controller & Save For a Future Update...Replace this with a much simpler Learn More option

Week 5
-Rate and Share Button Lets Users Share This App on Facebook
-Put iAds Banner on TitleScreen
-Write Basic Instructions for New Users
-100 Items Listed in Database

Week 6
-Fix All Remaining Memory Allocation Issues
-Test With 5 Users (Pay Attention to Time it Takes to Load Data From Parse)
-200 Items Listed in Database
-Complete MVP

Week 7
-Complete All UI Graphics
-Add Basic Instructions for New Users
-300 Items Listed in Database

Week 8
-App Logo
-Launch Screen
-400 Items listed in Database