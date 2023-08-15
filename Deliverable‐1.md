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
This document specifies requirements for a simple application for food and carpooling requests.
Aimed to web-page development, this application allows users to:

- See local restaurants and its Menus 
- Manage food orders (Place, take, cancel)
- Manage carpooling requests (Place, take, cancel) 
- Chat with its service provider 
- See recent orders and recommendations
- Rate requests
- Emergency contact someone

## 1.3 Product overview
### 1.3.1 Product perspective
- **System Interfaces**: The system runs on the latest versions of Chrome and Brave browser on Windows,Linux and Mac

- **User Interfaces**: Users will interact with the platform through an intuitive web interface, initially consisting of two main views "restaurants" and "carpooling". They will be able to search, request and take services.

- **Hardware interfaces**: The system will run within the chosen cloud storage service.

- **Software Interfaces**: 
  - Integration with Maps and Geolocation API.
  - Integration with Reviews and Ratings System

- **Communication Interfaces**: The system uses HTTPS protocols for secure communication between the user's browser and the server.
### 1.3.2 Product functions
Product functions describe further in section **3.2 functions**

### 1.3.3 User characteristics
There is no particular distinction in the users that use our app, however, we anticipate that the most likely users will be college students (between the ages of seventeen and forty) because they are more familiar with these platforms and use them more frequently.

### 1.3.4 Limitations
-**Regulatory policies:** We must comply with government laws for digital services, which implies extensive research and consulting work.

-**Interfaces to other applications:** A sudden change in the policies of external services or shutdown of external services.

-**Parallel operation:** The server must have sufficient capacity to process the volume of requests, which may incur higher costs for storage services.

-**Audit functions:** Tracking the activity and position of users can affect the efficiency and performance of the system.

-**Quality requirements:** Service quality and reliability are critical to maintaining user satisfaction, which imposes constraints on response times, availability and system efficiency.

-**Safety and security consideration:** Security and privacy measures must be implemented to protect user data and ensure secure transactions. This implies security expertise and good development practices.
 -The safety of users in carpooling trips must be guaranteed without legal compromise.

-**Physical/mental considerations:** The design must be intuitive for all users, which means taking into consideration several conditions and population groups.

### 1.4 Definitions
- **MS:** Main system
- **FS:** Food system
- **CS:** Carpooling system

# 2. References 

# 3. Specific requirements

## 3.1 External interfaces
## 3.2 Functions

- Accept User Registration
- Log In/Log Out
- Create a Delivery Request
- View Delivery Status
- Accept/Decline Delivery Request
- Confirm Delivery Completion
- Browse Available Carpool Rides
- Offer a Carpool Ride
- Request to Join Carpool
- Confirm Carpool Ride
- Cancel Carpool Request/Ride
- Rate Users (Delivery/Carpool)
- View User History
- Notifications for New Requests/Rides
- Manage Account Settings
- Contact Support
- Provide Feedback
- Search for Locations on Campus
- Estimate Delivery/Carpool Time
- Display Map with Route for Delivery/Carpool

## 3.3 Usability requirements

#### 1. Effectiveness:

- The app shall enable users to create and confirm a delivery request or carpool ride within 2 minutes.
- Users shall have the ability to easily track the real-time status and progress of their active delivery or carpool request.
- The app shall ensure that users can efficiently communicate and coordinate with other users involved in the same delivery or carpooling transaction.

#### 2. Efficiency:

- The app shall consistently load the main interface in under 3 seconds on standard campus network connections.
- Users shall be able to initiate a new delivery or carpool request from the home screen in no more than 2 taps.
- The app shall provide a quick and intuitive search feature for users to locate specific buildings or destinations on campus.

#### 3. Satisfaction:

- Post-interaction surveys shall reveal that 90% of users find the app's interface visually appealing and conducive to performing tasks.
- Users shall be able to provide feedback directly from within the app, and 80% of user-submitted feedback shall receive a response within 24 hours.
- The app shall offer personalized recommendations for delivery or carpool options based on user preferences, aiming to enhance user satisfaction.

#### 4. Contextual Navigation:

- The app shall seamlessly transition between delivery and carpooling modes, with an intuitive toggle or swipe gesture.
- Users shall have the ability to easily switch between ongoing delivery and carpooling activities without losing their progress or context.

#### 5. Error Handling:

- The app shall provide clear, concise, and user-friendly error messages in cases of failed actions, emphasizing solutions and necessary steps to rectify the situation.
- Users shall be able to recover from errors or interruptions in the app's functionality without losing important data or encountering undue inconvenience.

## 3.4 Performance requirements

#### 1. Concurrent User Capacity:

- The app should support a minimum of 800 simultaneous users during peak usage hours, without compromising responsiveness or user experience.

#### 2. Response Time for Requests:

- The app shall process and respond to user-initiated actions, such as creating a delivery request or joining a carpool, within 2 seconds under normal workload conditions.

#### 3. Data Throughput for Map Rendering:

- The app shall ensure that map data and route rendering for both delivery and carpooling functions are completed within 3 seconds for distances up to 10 kilometers.

#### 4. Notification Delivery Latency:

- The app's push notifications, such as updates on accepted requests or upcoming carpool rides, shall be delivered to users' devices within 5 seconds of the corresponding event.

#### 5. Data Storage and Retrieval:

- The app's database shall have the capacity to store and retrieve up to 10,000 user profiles and associated delivery and carpooling data, with a maximum data retrieval time of 1 second for user-specific information.

## 3.5 Logical database requirements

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

#### 1. Integration with University Systems:

- The app shall be designed to integrate with the university's existing authentication system, ensuring a single sign-on experience for users.
- The app's user profiles shall be linked with university identification details for verification purposes.

#### 2. Scalability for Future Growth:

- The app's architecture shall allow for easy scalability to accommodate a growing user base and increasing demand for delivery and carpooling services within the university campus.

#### 3. Accessibility Standards:

- The app's user interface shall adhere to accessibility standards (e.g., WCAG) to ensure that all users, including those with disabilities, can effectively use the app.

#### 4. Real-time Data Updates:

- The app's design shall enable real-time updates for delivery and carpooling statuses, ensuring users receive timely information about their requests and rides.

#### 5. Limited Third-Party Integrations:

- The app shall limit third-party integrations to essential services that enhance the user experience, prioritizing security and minimizing potential vulnerabilities.

# 4. Video