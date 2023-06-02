### Week 3 -> Assumptions

It's important to make some assumptions about certain aspects of the project that we might not know for certain. These assumptions are reasonable beliefs that we have about the project, based on our research and industry trends. For example, in our food delivery system project, we might assume that we'll have a wide user base, or that we'll partner with multiple restaurants. Writing down these assumptions helps us to clarify our thinking and make sure that everyone on the team is on the same page. It also gives us a starting point for further research and analysis. As we work on the project and gather more information, we may need to adjust our assumptions or add new ones, but having them written down from the beginning gives us a solid foundation to work from.


### Week 4 -> Functional requirements/ Use Case & Activity Diagram

What was added in the food delivery project this week contains a wealth of information about the system, including functional requirements, use case diagrams, and activity diagrams. The functional requirements outline the specific features and capabilities that the app must have, such as real-time tracking of order status, multiple payment options, and the ability to schedule deliveries. The use case diagrams detail the various actors involved in the system, such as customers, restaurants, and delivery personnel, as well as the interactions between them. Finally, the activity diagrams provide a visual representation of the various scenarios and processes involved in the system, such as the order tracking process and the delivery scheduling process. Together, these resources provide a comprehensive understanding of the food delivery app and how it works.


### Week 5 -> Activity and State Diagrams

In the 4th week my task was to complete a couple of activity and state diagrams. The first activity diagram I did was Delivery Person Authentication which is a visual representation of the steps involved in authenticating a delivery person who is accessing the food delivery system. It outlines the process that the delivery person must follow to enter their login information and verify their credentials. If the login information is valid, the delivery person is directed to the Delivery Management Interface, which allows to view and manage their assigned deliveries. If the login information is not valid, an error message is displayed, and the delivery person is not granted access to the system. The purpose of this activity diagram is to ensure that only authorized delivery persons can access and manage the food deliveries, which help to maintain the security and integrity of the system. After this I also had to complete the Administrator Authentication which basically includes the same steps like the Delivery Person Authentication but in place of the Delivery Management Interface being displayed, the Administrator Dashboard is displayed. Also the login information will be verified only if the administrator will input the right one. Next I had to complete a Transport Menu activity diagram which includes the steps in selecting a transport method, such as bike, car or by foot, and the price being adjusted based on the selection. Then the user proceeds to checkout and makes the payment, receiving an order confirmation. After that I completed the Delivery Scheduling activity diagram which illustrates the process of scheduling a delivery for an order. The diagram shows the steps involved in selecting a delivery date and time for an order, proceeding to checkout, making payment and receiving a confirmation with the scheduled delivery time. Next I completed a Convenient and Secure Payment Options activity diagram involves choosing a payment method, entering payment information, verifying payment details, completing a transaction, and receiving a payment confirmation. 

As about the state diagrams, I had to create one about Delivery Performance Tracking. This one is includes different states that a delivery person can be in depending on the number of orders they have completed. The states include "No Orders Completed", "1-10 Orders Completed", "11-50 Orders Completed", and "Over 50 Orders Completed". Each state has a corresponding attribute that indicates the number of orders completed. This diagram is helpful for tracking the performance of delivery persons and ensuring that they are meeting their targets.


### Week 6 -> Functional Requirements
 
In the 6th week, I focused on defining functional requirements for our food delivery app. One of the key areas I worked on was the menu and ordering system, ensuring that the app displays menus from various restaurants and enables customers to easily browse dishes and place orders. Additionally, I delved into real-time tracking, ensuring that the app provides customers with up-to-date information on order status and delivery personnel, enhancing transparency and convenience. Another aspect I addressed was the transport menu, allowing users to choose their preferred mode of transportation, be it walking, motor-bike, or car, with prices adjusted accordingly. Lastly, I focused on delivery scheduling, implementing a feature that allows customers to schedule deliveries for specific dates and times, catering to larger orders or special events. These functional requirements aim to enhance the overall user experience and streamline the food delivery process.

### Week 7 -> Sequence, Class and Communication Diagrams

This week, I made significant progress in developing our food delivery service software. I created several sequence diagrams to enhance various functionalities. The Customer Support Sequence Diagram outlines the process of customer support interaction, ensuring smooth communication and issue resolution. The Discount Chances Sequence Diagram demonstrates how the system applies discounts to customer orders based on specific conditions. Additionally, the Geolocation Service Sequence Diagram highlights the integration with a geolocation service to retrieve accurate location information. The In App Messaging Sequence Diagram showcases real-time communication capabilities within the application. Lastly, the Loyalty Program Sequence Diagram illustrates the user's interaction with our loyalty program system.

Furthermore, I created two class diagrams that contribute to the overall structure and organization of the software. The Payment class diagram encompasses the entities and relationships related to payment processing, ensuring a robust and secure payment system. The Rating and Reviews class diagram outlines the entities involved in capturing and managing customer ratings and reviews, facilitating valuable feedback and enhancing the user experience.

Additionally, I worked on a collaboration diagram specifically focused on Delivery Tracking. This diagram showcases the collaboration between the user, delivery service, and delivery person during the delivery process. It provides insights into how users can track their deliveries, receive updates, and interact with the delivery person for any necessary changes or inquiries.

### Week 8 -> Requirements

This week, my work primarily focused on defining non-functional requirements for the food delivery service project. As part of the Product Requirements, I delved into the user interface requirements, usability, and efficiency aspects of the system.

For the user interface requirements, I carefully designed and grouped the interfaces based on the user roles. The Customer Interface offers a seamless and intuitive platform for customers to browse restaurants, view menus, place orders, and track their order status in real-time. Multiple secure payment options enhance convenience during checkout, while the ability to provide ratings and reviews contributes to the overall user experience.

In terms of usability, I emphasized the importance of an intuitive and user-friendly interface that allows customers to navigate effortlessly through the system. I incorporated features such as search functionality, filtering options, and a streamlined checkout process to enhance the overall usability and make it easy for customers to find desired restaurants, dishes, and complete their orders quickly.

Efficiency was another crucial aspect I focused on. I ensured that the system processes orders swiftly, minimizes load times, and optimally utilizes resources to handle a high volume of concurrent user requests. The checkout process was streamlined to reduce any unnecessary steps, and performance monitoring and optimization mechanisms were implemented to continuously enhance system performance.

By addressing these non-functional requirements, the food delivery service aims to provide a seamless and efficient user experience. The user interface requirements, usability enhancements, and efficiency measures contribute to a user-friendly and high-performing system that meets the needs and expectations of customers.

Throughout the week, I dedicated my efforts to thoroughly defining these requirements and ensuring they align with the goals of the project.

### Week 9 -> Entity Relationship Diagram

During this week, I focused on developing the Entity Relationship Diagram (ERD) for our food delivery service project. The ERD serves as a visual representation of the relationships between different entities in our system. It provides a comprehensive overview of how data is structured and related within our application.

To create the ERD, I identified and defined various entities that play key roles in our food delivery service. These entities include: 
1. Restaurant
2. Menu
3. Order
4. Customer
5. Delivery Person
6. Payment
7. Rating and Review
8. Food Item
9. Category

These entities represent the main components and entities involved in the food delivery service, encompassing restaurants, menus, orders, customers, delivery personnel, payments, ratings, reviews, food items, and categories. Each entity has been carefully designed to capture the relevant attributes and characteristics associated with it.

I then established the relationships between these entities to establish the connections and dependencies within the system. These relationships include associations such as Restaurant-Menu, Restaurant-Category, Customer-Order, Customer-Rating and Review, and many more. These connections allow us to navigate and query the data efficiently, providing a seamless user experience.

By creating the ERD, we now have a solid foundation for understanding the data model of our food delivery service. It provides a clear representation of how different entities interact and how data flows between them. This diagram will be instrumental in guiding the development process, ensuring that our system accurately captures and manages the necessary information.

Overall, the creation of the Entity Relationship Diagram was a significant milestone in our project this week. It brings us one step closer to developing a robust and efficient food delivery service, providing value to our customers and streamlining the delivery process.

Despite the ER diagram I also focused on refining the sequence diagrams for the food delivery service and ensuring they adhered to the proper standards and regulations. I carefully reviewed the existing sequence diagrams, identified areas that required improvement, and made the necessary adjustments.

I paid close attention to the sequence of interactions between different system components and entities, ensuring that the flow of events accurately represented the intended functionality of the system. I clarified any ambiguous steps and ensured that the diagrams provided a clear and concise representation of the system's behavior.