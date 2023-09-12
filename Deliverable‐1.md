# Deliverable 1: Project definition and Software Requirements Specification

# Content

- [1. Introduction](#1-introduction)
 - [1.1 Purpose](#11-purpose)
 - [1.2 Scope](#12-scope)
 - [1.3 Product overview](#13-product-overview)
   - [1.3.1 Product perspective](#131-product-perspective)
   - [1.3.2 Product functions](#132-product-functions)
   - [1.3.3 User characteristics](#133-user-characteristics)
   - [1.3.4 Limitations](#134-limitations)
 - [1.4 Definitions](#14-definitions)
- [2. References](#2-references)
- [3. Specific requirements](#3-specific-requirements)
 - [3.1 External interfaces](#31-external-interfaces)
 - [3.2 Functions](#32-functions)
 - [3.3 Usability requirements](#33-usability-requirements)
 - [3.4 Performance requirements](#34-performance-requirements)
 - [3.5 Logical database requirements](#35-logical-database-requirements)
 - [3.6 Design constraints](#36-design-constraints)
- [4. Video](#4-video)

# 1. Introduction
## 1.1 Purpose

Our purpose is to enhance the student experience on campus by providing an easy-to-use platform for food deliveries from local restaurants and carpooling services. This initiative aims to optimize mobility, reduce waiting times for orders and allow students to generate revenue. With "Bring-U", we envision a university environment in which students meet their on-campus needs in a faster and more accessible way.

## 1.2 Scope
Aimed to web-page development, Bring-u is intended to be use by any user within campus. Creating an account, this application will allow users to:
See local businesses in the campus and its products, place orders and stablish contact with it's service provider, also if wanted take deliveries and complete them. Not only does it make university life easier by reducing tedious queues and waiting time, but it also provides additional income to students while they pursue their academic activities.

## 1.3 Product overview
### 1.3.1 Product perspective

This is an independant project that isn't intended to be part of a greater system, that's why all integrations are locally implemented. This webpage will run in the commercial known browsers, such as Chrome or Brave and deployed in the choosen cloud server. In case of incluiding the carpooling system, we'll look forward integrating Google Maps API.

### 1.3.2 Product functions
In general, bring-u allows the user to create a profile that gives him access to: see available products, place orders, take delivery requests if wanted and talk with the assigned delivery man trough an internal chat system.

### 1.3.3 User characteristics
There is no particular distinction in the users that use our app, however, we anticipate that the most likely users will be college students (between the ages of seventeen and forty) because they are more familiar with these platforms and use them more frequently.

### 1.3.4 Limitations
**Regulatory policies:** We must comply with government laws for digital services, which implies extensive research and consulting work.

**Interfaces to other applications:** A sudden change in the policies of external services or shutdown of external services.

**Parallel operation:** The server must have sufficient capacity to process the volume of requests, which may incur higher costs for storage services.

**Audit functions:** Tracking the activity and position of users can affect the efficiency and performance of the system.

**Quality requirements:** Service quality and reliability are critical to maintaining user satisfaction, which imposes constraints on response times, availability and system efficiency.

**Safety and security consideration:** Security and privacy measures must be implemented to protect user data and ensure secure transactions. This implies security expertise and good development practices.
 -The safety of users in carpooling trips must be guaranteed without legal compromise.

**Physical/mental considerations:** The design must be intuitive for all users, which means taking into consideration several conditions and population groups.

### 1.4 Definitions
- **MS:** Main system
- **CS:** Carpooling system

# 2. References 

- [Google maps API](https://developers.google.com/maps/documentation)
- [Lista restaurantes EAFIT](https://www.eafit.edu.co/servicios/restaurantes-y-cafeterias/Paginas/restaurantes-y-cafeterias.aspx)


# 3. Specific requirements

## 3.1 External interfaces

_In case of incluiding the carpooling system or extending the project functionalities:_

#### Google maps API
Google maps API is intented to provide a visual representation of the area trough the use of maps. It will be shown when a user wants to take a carpooling request in the carpooling view, showing in map the routes of a selected carpooler. It also will appear as an "iframe" or image in image component.


## 3.2 Functions
**FMS0:** If the form fields are properly filled, then, the main system shall allow the user with the ability to sign-up.  

**FMS1:** If the user exists in database and the in info is correct then, the main system shall provide the user with the ability to login 

**FMS2:** The main system shall provide the user with the ability to browse between all available restaurants and products

**FMS3:** The main system shall provide the user with the ability to search a desired business within the campus. The business will be show if and only if exists in database, if exits if must allow the user to click on it and see more details.  

**FMS4:** If the user clicks a product, the main system shall provide the user with the ability to place a delivery request  

**FMS5:** After placing a delivery request, the main system shall be able to show from the database all the active user orders.  

**FMS6:** If a user is logged as delivery man, then, the main system shall be able to show from database all available orders to deliver if and only if they aren’t taken.  

**FMS7:** If a user is logged as delivery man, then, the main system shall provide the user with the ability to take delivery orders. An order can be taken if and only if the delivery man doesn’t have another taken orders at the moment and another one didn’t take it yet.  

**FMS8:** If a user is logged as delivery man, then, the main system shall provide the user with the ability to cancel delivery orders. The order shall be removed from the associated orders to this delivery man in database.  

**FMS9:** If a user is logged as delivery man and has taken an order request, the main system shall the provide the user with the ability to confirm delivery of the order. This confirmation is accepted if and if the user that requested the services verifies its order arrival too.  

**FMS10:** The main system should provide the user with the ability to rate its delivery man. If and only if and the order has been delivered.   

**FMS11:** The main system should provide the user with the ability to see all the orders in its history. If and only if the order has been completed or cancelled.  

**FMS12:** The main system should be able to show notifications, related with order status, offers and useful information.   

**FMS13:** The main system should provide the user with the ability to manage account settings, such as updating info and deleting its profile.   

**FMS14:** The main system could provide the user with the ability to contact support.  

**FMS15:** The main system could provide the user with the ability to send feedback.  

**FMS16:** If the user is logged as a staff user, the main system shall me provide the user with the ability to upload a photo of today restaurant's menu , that later on will be processed by the image to text AI model. If the info is correct, the menu of the restaurant is updated. 

**FMS17:** If the user had place and order and this one has been taken by a delivery man, then, the main system shall provide de user with the ability to chat with the delivery man and viceversa. The chat will be open if and only if the order hasn't finished.

**FCS0:** In case the carpooling system is included, the main system shall provide the user with the ability to register as carpooler provider.  

**FCS1:** In case the carpooling system is included, the carpooling system shall provide the user with the ability to browse all the available carpool rides. If and only if the carpoolers are available.  

**FCS2:** In case the carpooling system is included, the carpooling system shall provide the carpooler with the ability to offer a carpooler ride. If and only if there isn’t another active carpooler ride.   

**FCS3:** In case the carpooling system is included, the carpooling system shall provide the user with the ability to join a carpooling ride. If and only if there isn’t another active carpooling ride.  

**FCS4:** In case the carpooling system is included, the carpooling system shall provide the user with the ability to confirm a carpooling ride. If and only if the carpooler accepted the request previously.  

**FCS5:** In case the carpooling system is included, the carpooling system shall provide the user with the ability to cancel its carpooling request. If and only the order hasn’t been confirmed.  

**FCS6:** In case the carpooling system is included, the carpooling system could be able to calculate from request the approximated time of when it’s carpooler will arrive.  

**FCS7:** In case the carpooling system is included, the carpooling system could be able to show from a map all the available carpoolers and their routes.  

## 3.3 Usability requirements

#### 1. Effectiveness:

**UR0:** The app shall enable users to create and confirm a delivery request or carpool(if included) ride within 2 minutes.  
**UR1:** Users should have the ability to easily track the real-time status and progress of their active delivery or carpool request.  
**UR2:** The app shall ensure that users can efficiently communicate and coordinate with other users involved in the same delivery or carpooling transaction.  

#### 2. Efficiency:

**UR3:** The app shall consistently load the main interface in under 3 seconds on standard campus network connections.  
**UR4:** Users shall be able to initiate a new delivery or carpool request from the home screen in no more than 3 taps.  
**UR5:** The app shall provide a quick and intuitive search feature for users to locate specific buildings or destinations on campus.  

#### 3. Satisfaction:

**UR6:**  Post-interaction surveys shall reveal that 90% of users find the app's interface visually appealing and conducive to performing tasks.  
**UR7:** Users shall be able to provide feedback directly from within the app, and 80% of user-submitted feedback shall receive a response within 24 hours.  
**UR8:** The app shall offer personalized recommendations for delivery or carpool options based on user preferences, aiming to enhance user satisfaction.  

#### 4. Contextual Navigation:

**UR9:** In case the carpooling system is included, the app shall seamlessly transition between delivery and carpooling modes, with an intuitive toggle or swipe gesture.  
**UR10:** In case the carpooling system is included, Users shall have the ability to easily switch between ongoing delivery and carpooling activities without losing their progress or context.  

#### 5. Error Handling:

**UR11:** The app shall provide clear, concise, and user-friendly error messages in cases of failed actions, emphasizing solutions and necessary steps to rectify the situation.  
**UR12:** Users shall be able to recover from errors or interruptions in the app's functionality without losing important data or encountering undue inconvenience.  

## 3.4 Performance requirements

**PR00:** The app should support a minimum of 800 simultaneous users during peak usage hours, without compromising responsiveness or user experience.  

**PR01:** The app shall process and respond to user-initiated actions, such as creating a delivery request or joining a carpool, within 2 seconds under normal workload conditions.  

**PR02:** The app shall ensure that map data and route rendering for both delivery and carpooling functions are completed within 3 seconds for distances up to 10 kilometers.  

**PR03:** The app's push notifications, such as updates on accepted requests or upcoming carpool rides, shall be delivered to users' devices within 5 seconds of the corresponding event.  

**PR04:** The app's database shall have the capacity to store and retrieve up to 10,000 user profiles and associated delivery and carpooling data, with a maximum data retrieval time of 1 second for user-specific information.  

## 3.5 Logical database requirements
**LDR1: **
The system must be buil based on the following entities:

#### 1. Types of Information and Frequency of Use:

- The database shall store user profiles, including personal details, contact information, and user preferences, which are frequently accessed for authentication, transaction history, and personalized recommendations.

#### 2. Accessing Capabilities:

- User data shall be accessible to authenticated users, allowing them to view and manage their delivery and carpooling activities, as well as past transaction history.
- Admin-level access shall be granted to authorized support personnel for resolving user issues and addressing system anomalies.

#### 3. Data Entities and Relationships:

- The database shall define entities such as "User," "Delivery Request," "Carpool Ride," and "Location."
- Relationships shall be established between users and their respective delivery and carpooling activities, capturing associations between drivers, passengers, and delivery recipients.

#### 4. Integrity Constraints:

- User authentication information, such as usernames and passwords, shall be securely hashed and stored to maintain data privacy and prevent unauthorized access.
- Delivery and carpooling requests shall have mandatory fields to ensure essential information is consistently captured.

#### 5. Data Retention Requirements:

- User profiles and associated transaction history shall be retained for a minimum of 12 months to support dispute resolution and historical reference.
- Delivery and carpooling records that are older than 6 months and have been completed or canceled shall be archived to optimize database performance.

## 3.6 Design constraints

**DC00:** The app's architecture shall allow for easy scalability to accommodate a growing user base and increasing demand for delivery and carpooling services within the university campus.

**DC01:** The app's user interface shall adhere to accessibility standards (e.g., WCAG) to ensure that all users, including those with disabilities, can effectively use the app.

**DC02:** The app's design shall enable real-time updates for delivery and carpooling statuses, ensuring users receive timely information about their requests and rides.

**DC03:** The app shall limit third-party integrations to essential services that enhance the user experience, prioritizing security and minimizing potential vulnerabilities.

# 4. Video
[LINK](https://drive.google.com/file/d/1SUQD0kN9nhSILnPV-zjh5y-zaP7Lllyg/view)