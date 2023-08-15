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
## 3.4 Performance requirements
## 3.5 Logical database requirements
## 3.6 Design constraints

# 4. Video