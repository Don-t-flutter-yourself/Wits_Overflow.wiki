# Overview

"Wits overflow is not only a website it's a feeling for computer science developers". The wits overflow website is designed to allow access to qualitative and very well curated batch of answers. It features questions and answers on a wide range of topics in computer programming, people like  wits developers expose and discuss the problem they are facing with about software development and some other people answer to these questions.

A user of the website is able create an account, use their credentials to log into the website and be able to access a dashboard after log in. Then a user is able to ask any question they like, to make things a bit easier, the user is able to add a caption to the question so that other users can easily find it with a simple search. A user is able to have their passwords hidden when typing it ahead of logging onto the website. 

A user is able to view questions asked by other users and provide answers to those they think they know. They are also able to to mark an answer correct for a question of their own. A user is also able to view full details of questions to see the user who asked it and many other details. Lastly the user is able to view their profile page to see their personal information, and as the website is continue being developed, they would be able to edit their profile in later sprints.

A user is able to vote for answers, whether they like an answer or not. In this case there is a like and dislike button for users to use as to show how they feel about certain answers. When a new user signs up, they are able to see the centered sign up page as well as a very appealing background. A user is also able to see a very visually appealing answer page, they are able to get drawn by it to stay on the website. Another thing a user is able to do is search for a certain question, we know that it's highly possible user might have the same questions, instead asking it multiple times, they are able to search for it and the answers related to it. Lastly for this sprint, a user is able to see relatable content on the dashboard such as frequently asked questions, recently asked questions/answer or just general information about the website.

The website is almost done at this point, just a few things to add. A small feature we added was that users should be able to select a category when they post a question so that it is easier for users to find questions they are looking for. Now that the category feature has been added, users should also be able to search and view questions by it. It saves so much time as you can just select the "Math" category for example and it will show the questions related to it. Lastly users should be able to add friends to their friends list, a request should be sent to a friend you are trying to add and they should be able to accept it. And as we have implemented the add friend feature, users should be able to also view their friends list on the friends page.


## High-level Outline
### Sprint 1
1. Need to allow creation of account
 * Use google email account
 * Use database to store user credentials

2. Needs to allow log in
 * Will use user credentials to log in
 * Use firebase database for authentication

3. Needs to be able to access  the database
 * Use database to verify user then give access to dashboard.

4. Needs to have a protected password
 * Hide password with astericks both on the front end and database.

5. Needs to be able to post a question
 * Use database to store user questions
 * Populate all questions asked by users

### Sprint 2

1. Needs to be able to answer a question
 * Store user' answers in the database
 
2. Needs to be able to view answers
 * Get user' answers of questions from the database
 * Populate them on the website

3. Needs to mark answers to your question correct/incorrect
 * Have a correct/incorrect tick

4. Need to see full details of a questions
 * Get user data, date, time of a question from the database
 * Display the information on the website.

5. Need to view profile page
 * Display user's personal details on page
 * Get information from the database

Logical View: Class Diagram

From the logical view of the diagram, we get to understand the functionality provided to the user. It decomposes the system into key abstraction namely classes and objects. And in this sprint we have the user class working with the other classes to achieve this sprint’s goal. The user class is able to access the details class when a user selects to see full details of a post.
![Class Diagram drawio](https://user-images.githubusercontent.com/100839097/192772721-1f0ae5af-973a-44b6-be27-101d735a45f3.png)

Development View: Component Diagram

The development view is concerned with software administration from the point of view of the programmer. It focuses on the components, in this case that would be the website, database and server and how they connect to work together. When a user select a functionality, the website requests from the database using a server.
![Component drawio](https://user-images.githubusercontent.com/100839097/192772951-bead1094-d19d-458c-9d8a-adf72119bf8a.png)

Physical View: Deployment Diagram

Deployment diagram models the physical artifacts on nodes. It explains the physical view, like where the website can be run and that could be a smartphone device or your computer.
![Deployment drawio](https://user-images.githubusercontent.com/100839097/192773334-1773cbf4-f4c9-4cc3-8d63-9956cf13876c.png)

Process View: Sequence Diagram

The sequence diagram shows how components/objects in a system interact. It describes the process in terms of functionality when in use. Like when a user wants to view profile page.
![SequenceDiagram drawio](https://user-images.githubusercontent.com/100839097/192773646-f1d2f792-b209-442e-9692-3f3208a825e6.png)

Scenario: Use case Diagram

Use case diagrams describe the system’s architecture through use case. 
![UseCaseDiagram drawio](https://user-images.githubusercontent.com/100839097/192773764-4d3b33cb-9d81-4052-9649-139e29be5d56.png)


### Sprint 3

1. Needs to be able to vote answers.
* Update database with new answer status.
* Use thumbs up/down for voting.

2. Needs to have a centered sign up page.
* Change css file for sign up.
* Adjust so it works for diffferent devices.

3. Needs to have visually appealing answer page.
* Use css features to add more appealing appearance.

4. Needs to have search function.
* Machine learning to learn already existing questions.

5. Needs to have a more informative dashboard.
* Get data from firebase database.
* Display data on the dashboard.

Logical View: Class Diagram

From the logical view of the diagram, we get to understand the functionality provided to the user. It decomposes the system into key abstraction namely classes and objects. And in this sprint we have the user class working with the other classes to achieve this sprint’s goal. The user class is able to access the dashboard class to find out more information about the website and questions that have been previously asked.
![ClassDiagram3 drawio](https://user-images.githubusercontent.com/100839097/195011412-8cd9ca0e-643b-4ea6-bf13-8351de25673d.png)

Development View: Component Diagram

The development view is concerned with software administration from the point of view of the programmer. It focuses on the components, in this case that would be the website, database and server and how they connect to work together. When a user select a functionality, the website requests from the database using a server.
![Component drawio](https://user-images.githubusercontent.com/100839097/195011550-23f94966-833e-4653-92f2-e6579172d1a6.png)

Physical View: Deployment Diagram

Deployment diagram models the physical artifacts on nodes. It explains the physical view, like where the website can be run and that could be a smartphone device or your computer.
![Deployment drawio](https://user-images.githubusercontent.com/100839097/195011740-9a5b4e76-4e33-4d61-95f5-340f75507871.png)

Process View: Sequence Diagram

The sequence diagram shows how components/objects in a system interact. It describes the process in terms of functionality when in use, An example would be when a user searches for a question on the previously answered questions, the sequence describes the steps taken to achieve that.
![SequenceDiagram3 drawio](https://user-images.githubusercontent.com/100839097/195012110-3c465410-a1b7-4a15-a194-a7ad8d063b05.png)

Scenario: Use case Diagram

Use case diagrams describe the system’s architecture through use case. 
![UseCase3 drawio](https://user-images.githubusercontent.com/100839097/195012246-4ec530e6-6585-4597-856a-660bbf936e01.png)


### Sprint 4

1. Needs to be able to choose a category when posting a question.

* Have dropdown with different categories.

2. Needs to be able to search by category.

* Machine learning to learn about already existing categories.

3. Needs to be able to view by categories.

* Group questions by categories.
* Get the questions from the database.
* Display them on the posts page.

4. Needs to be able to add friend.

* Send request link to friend.
* Show notification that a friend wants to add a user.

5. Needs to be able to view friends list.

* Get friends saved on the database.
* Display them on the friends page.


Logical View: Class Diagram

From the logical view of the diagram, we get to understand the functionality provided to the user. It decomposes the system into key abstraction namely classes and objects. And in this sprint we have the user class working with the other classes to achieve this sprint’s goal. The user class is able to access the friendlist class to get more information about friends that a user has.
![ClassDiagram4- drawio](https://user-images.githubusercontent.com/100839097/197503734-3f49f2f5-4b72-4415-b64f-f93bbdb1f696.png)


Development View: Component Diagram

The development view is concerned with software administration from the point of view of the programmer. It focuses on the components, in this case that would be the website, database and server and how they connect to work together. When a user select a functionality, the website requests from the database using a server.
![Component drawio](https://user-images.githubusercontent.com/100839097/197503857-2bb71b30-936c-4575-8f1f-38c2dd961052.png)


Physical View: Deployment Diagram

Deployment diagram models the physical artifacts on nodes. It explains the physical view, like where the website can be run and that could be a smartphone device or your computer.
![Deployment drawio](https://user-images.githubusercontent.com/100839097/197503943-dd4e8920-b32e-4f66-a633-a814c100e3a7.png)


Process View: Sequence Diagram

The sequence diagram shows how components/objects in a system interact. It describes the process in terms of functionality when in use, An example would be when a user searches for a question by a category on the previously answered questions, the sequence describes the steps taken to achieve
![SequenceDiagram4 drawio](https://user-images.githubusercontent.com/100839097/197504233-e7070db5-61c2-4278-b800-edb22e3d41c2.png)
 that.


Scenario: Use case Diagram

Use case diagrams describe the system’s architecture through use case.
![UseCase4 drawio](https://user-images.githubusercontent.com/100839097/197504296-100dea0a-718b-4432-8060-14e508de28c1.png)




