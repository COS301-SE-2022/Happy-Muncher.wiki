# introduction

The Happy Muncher App is a useful food budgeting and management app.  It can be essential for students who are transitioning to living on their own or users who are extremely busy with work or managing a home or large family. There are many things to consider when you become responsible for your own, or someone else's, food provision, such as price/spending, wastage and making healthy food choices. 
The grocery list feature of the app will help users with their shopping by keeping them prioritised and organised and will help them prevent forgetting to buy an item. 
The budgeting feature will allow users to plan their expenses and ensure that they don’t waste money by buying unnecessary goods. This app saves time by doing the budgeting for you. It will make it easier to keep track of long-term financial progress and it can help you achieve specific financial goals. The Inventory feature will help busy people/students keep track of their food supply. It includes an expiry date tracker, which allows you to save money and make the most of your food, because you don’t waste.
This app also has a Meal planner and Recipe Book, which has a wide variety of food options, healthier alternatives and helps with meal prep.
There is a lack of awareness around financial management in South Africa which can lead to food insecurity as households cannot manage their funds for food purchasing. This app can prevent food insecurity within a household by planning your food purchasing as its main purpose is financial planning around food.  
The Sales and deals feature, also saves money and time and can also increase food security in a household by finding the cheapest food deals and thus making food more easily accessible.
The Happy Muncher app can provide a solution to these problems as a budgeting app.

# System (Functional) Requirements
a. System Core Requirements  
i. Login
1. A user should be able to login with any email or
through the use of the google auth api
2. Users should remain logged in irrespective of closure of the app,
sign out should only happen through a signout out button within the
app
ii. Inventory
1. A user should be able edit the inventory
2. The inventory should be automatically updated from the grocery list
when items have been bought
3. The user should be able to specify quantities and expiration dates
4. The user should receive notifications regarding the inventory eg.
products about to expire, items that were added to the grocery list
iii. Grocery list
1. The user should be able to add and remove items
2. The list should be convertible to a checklist when shopping
3. The list should update the inventory when an item has been
checked off
4. Ability to scan in receipts after shopping
5. Update the list and item prices based on the receipt
3 Diep in die berg,
Wapadrand, Pretoria, 0050 Retro Rabbit Jvandermerwe@retrorabbit.
co.za
iv. Budget
1. Allow users to add and edit a monthly budget
2. Create an estimate total per grocery list
3. Notify the user if estimate total is more than the budget
4. Update budget after shopping
5. Keep track of shopping sprees and amounts spent
v. Meal planner
1. Allows the user to enter 3 meals a day for a week or month
2. Caters for an ingredient list per meal
3. Checks inventory and updates shopping list according to ingredient
list
vi. Recipe book
1. Searchable recipes by food group, calories and cooking time
2. Indicate if the user has all the ingredients available or needs to go
shopping
3. Allows user to add recipe to meal planner and update grocery list
accordingly

b. System Optional Requirements
i. Sales and Specials available at grocery stores
1. Checks websites for items on special that is also on the users
grocery list
2. Notifies user of the deal
ii. Recipe recommendations
1. Recommend recipes based on the users previous meal choices and
grocery lists


4. Architectural Requirements (Optional)
Scalability: The system should be able to cater for the ever growing and changing
items, recipes, and budgets
Dynamic: Since this is a core building block of a solution it should cater for many
changes, the system thus needs to be build dynamically to reduce new feature


6. System Constraints


a. Open source software
b. Windows/Linus/MacOS for development
c. A machine that can run emulators / a physical mobile device to test the app on


7. System Design


a. A mobile application for both android and iOS
b. State management for in app centralized data access from memory or persisted
data
c. A backend to handle communication between mobile app requests and external
services
d. A database for persistent storage and access of data
e. API integration with external services

# Tech Stack 
Flutter, with Dart, is our chosen framework for our frontend development because:
Dart can be used for both Android and IOS.
Flutter Advantages
1. Same UI and Business Logic in All Platforms
2. Reduced Code Development Time
3. Increased Time-to-Market Speed
4. Similar to Native App Performance
5. Custom, Animated UI of Any Complexity Available
6. Own Rendering Engine
7. Simple Platform-Specific Logic Implementation
8. The Potential Ability to Go Beyond Mobile
(Dziuba, 2022)
VS Code with an emulator. We chose to use this IDE because:
The Live Share feature makes collaboration very easy and the app allows you to directly access a github repository. 
You can also add a lot of extensions which will make development easier and assist with problem solving.
Bloc and Cubit are state management packages that work with flutter.
We will use these to manage all states involved in our program. I believe we will use Cubit since we will only need simple state management.
We have chosen a PostgreSQL database for this project, because our team is very familiar with it, it is very expandable and it is known for protecting data integrity.
For Optical character recognition (OCR): 
Mindee: This OCR API allows you to turn any document into structured data. It has a use case for ‘Receipts and bills automated data extraction’. Data can be extracted from a scanned receipt and categorised according to time, date, supplier, total amount, expense category, taxes etc.
ML Kit Text Recognition API: Can recognize text in any Latin-based character set. It can also be used to automate data-entry tasks such as processing credit cards, receipts, and business cards. It is also a free and unlimited service.
Microsoft Azure: Extracts print and handwritten text in images and returns structured content. It provides 5000 free transactions per month.
Nanonets Receipt OCR for Data Extraction: It can auto-extract meaningful data fields such as sale price, total price, tax rate, tax amount, merchant name, date, discount & more.
These were the viable options we found which could extract text from a photo. These options are all free and open source. 


