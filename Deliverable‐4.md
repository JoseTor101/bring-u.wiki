# Deliverable 4: PMV + Documentation

# Content

- [1. Project requirements](#1-project-requirements)
- [2. Poster](#2-poster)
- [3. System design](#3-system-design)
  - [3.1 Logic view](#31-logic-view)
  - [3.2 Data model](#32-data-model)
  - [3.3 Implementation view](#33-implementation-view)
  - [3.4 Deployment view](#34-deployment-view)
- [4. Usability analysis](#4-usability-analysis)
- [5. Future work](#5-future-work)
- [6. Video](#6-video)


# 1. Project requirements
| Requirement Identifier | Requirement | Developed (Yes / No) |
|------------------------|-------------|-----------------------|
| FMS0                   | If the form fields are properly filled, then, the main system shall allow the user with the ability to sign-up. | Yes |
| FMS1                   | If the user exists in the database and the info is correct, then, the main system shall provide the user with the ability to log in. | Yes |
| FMS2                   | The main system shall provide the user with the ability to browse between all available restaurants and products. | Yes |
| FMS3                   | The main system shall provide the user with the ability to search a desired business within the campus. The business will be shown if and only if it exists in the database; if it exists, it must allow the user to click on it and see more details. | Yes |
| FMS4                   | If the user clicks a product, the main system shall provide the user with the ability to place a delivery request. | Yes |
| FMS5                   | After placing a delivery request, the main system shall be able to show from the database all the active user orders. | Yes |
| FMS6                   | If a user is logged as a delivery man, then, the main system shall be able to show from the database all available orders to deliver if and only if they aren’t taken. | Yes |
| FMS7                   | If a user is logged as a delivery man, then, the main system shall provide the user with the ability to take delivery orders. An order can be taken if and only if the delivery man doesn’t have another taken order at the moment and another one didn’t take it yet. | Yes |
| FMS8                   | If a user is logged as a delivery man, then, the main system shall provide the user with the ability to cancel delivery orders. The order shall be removed from the associated orders to this delivery man in the database. | Yes |
| FMS9                   | If a user is logged as a delivery man and has taken an order request, the main system shall provide the user with the ability to confirm delivery of the order. This confirmation is accepted if and only if the user that requested the services verifies its order arrival too. | Yes |
| FMS10                  | The main system should provide the user with the ability to rate its delivery man. If and only if the order has been delivered. | No |
| FMS11                  | The main system should provide the user with the ability to see all the orders in its history. If and only if the order has been completed or cancelled. | No |
| FMS12                  | The main system should be able to show notifications, related to order status, offers, and useful information. | Yes |
| FMS13                  | The main system should provide the user with the ability to manage account settings, such as updating info and deleting its profile. | No |
| FMS14                  | The main system could provide the user with the ability to contact support. | No |
| FMS15                  | The main system could provide the user with the ability to send feedback. | No |
| FMS16                  | If the user is logged as a staff user, the main system shall provide the user with the ability to upload a photo of today restaurant's menu, that later on will be processed by the image to text AI model. If the info is correct, the menu of the restaurant is updated. | Yes |
| FMS17                  | If the user had placed an order and this one has been taken by a delivery man, then, the main system shall provide the user with the ability to chat with the delivery man and vice versa. The chat will be open if and only if the order hasn't finished. | Yes |
| FCS0                   | In case the carpooling system is included, the main system shall provide the user with the ability to register as a carpooler provider. | No |
| FCS1                   | In case the carpooling system is included, the carpooling system shall provide the user with the ability to browse all the available carpool rides. If and only if the carpoolers are available. | No |
| FCS2                   | In case the carpooling system is included, the carpooling system shall provide the carpooler with the ability to offer a carpooler ride. If and only if there isn’t another active carpooler ride. | No |
| FCS3                   | In case the carpooling system is included, the carpooling system shall provide the user with the ability to join a carpooling ride. If and only if there isn’t another active carpooling ride. | No |
| FCS4                   | In case the carpooling system is included, the carpooling system shall provide the user with the ability to confirm a carpooling ride. If and only if the carpooler accepted the request previously. | No |
| FCS5                   | In case the carpooling system is included, the carpooling system shall provide the user with the ability to cancel its carpooling request. If and only if the order hasn’t been confirmed. | No |
| FCS6                   | In case the carpooling system is included, the carpooling system could be able to calculate from request the approximated time of when its carpooler will arrive. | No |
| FCS7                   | In case the carpooling system is included, the carpooling system could be able to show from a map all the available carpoolers and their routes. | No |

# 2. Poster
![Poster](https://github.com/JoseTor101/bring-u/blob/master/media/documentation/dev-4/poster.png)
# 3. System design
## 3.1 Logic view
![Logic view](https://github.com/JoseTor101/bring-u/blob/master/media/documentation/dev-4/logic-view.png)
## 3.2 Data model
![Data model](https://github.com/JoseTor101/bring-u/blob/master/media/documentation/dev-4/data-model.png)
## 3.3 Implementation view
![Implementation view](https://github.com/JoseTor101/bring-u/blob/master/media/documentation/dev-4/implementation-view.png)
## 3.4 Deployment view
![Deployment view](https://github.com/JoseTor101/bring-u/blob/master/media/documentation/dev-4/deployment-diagram.png)
# 4. Usability analysis

| Comment / Observation                                      | Possible Improvement Action                                                        | Improvement Implementation (Yes / No) |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------- | -------------------------------------- |
| Many things are in English                                  | Add an option to change the language of the application or switch everything to Spanish | No                                   |
| Help button                                                 | Create a button that redirects to a new page, possibly with a chatbot to assist the user if they are lost | Yes                                  |
| More clarity in the request section, the titles are confusing | Change the names and provide a more detailed description of what each option is for | No                                   |
| Promotions do not redirect to businesses                     | Add a property to the images so that they are related to the respective business and redirect us to it | Yes                                  |
| Nothing in the "About Us" section, should show the history of the application, members, and contact | Create a view for the "About Us" section where all relevant information about the team, history, and contact is mentioned | Yes                                  |
| Chat list should display the name of the person I'm talking to | Change the HTML in the chat to use the username instead of the chat ID           | No                                   |
| Likes the chat format, wants it to show the date and time    | None                                                                             | No                                   |
| Error occurs when nobody has taken my order and I click "Finish" | Add verification so that the "Finish Order" button only appears when the order has been taken by a delivery person | Yes                                  |
| Money handling should be within the application, don't know how much to pay the delivery person | Add virtual payment options and a flexible service reward system for delivery people based on certain criteria | Yes                                  |
| The page is visually too rustic                              | Work on the frontend of the page                                                  | Yes                                  |


# 5. Future work
For the future of the project, we can add in the first instance the requirements that were missing to finish, develop the application to the scope that we imagine.

A recommendation system would be very useful to engage the public, considering that we already use the ChatGPT API, this could be adapted for this purpose.

Having as a base the meal system, we can look for a way to implement the carpooling system, adding functionalities such as a map and a list of available services.

The visual part of the page can also be upscale. Due to time issues, the development of Bring-u was focused more on the functional than the visual aspect, and for the business model we focused at, to have a visually pleasing product is indispensable.

# 6. Videos
- Demostración: [Link](https://clipchamp.com/watch/SmQDXR7n2hy)
- Explicación: [Link](https://youtu.be/YhR3FUThF_A)