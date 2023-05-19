
### Week_3 -> Detailed description of a food delivery system

 In this document, I have provided a detailed description of a food delivery system project that aims to provide a convenient and efficient way for users to order food and for restaurants to manage their orders and delivery settings. The project is targeted towards individuals who prefer to order food online rather than physically visiting restaurants, as well as restaurant owners and managers who want to provide a high-quality service to their customers.

 As part of my contribution to the project, I have described the core functionalities of the system, including :
* user authentication, 
* restaurant search and selection
* menu browsing and item selection
* order placement and payment
* order tracking and delivery status
* user ratings and reviews
* restaurant management interface
* delivery management interface. 
I have also explained how these features will enhance the overall user experience and enable restaurant owners and managers to efficiently manage their operations.

   Additionally, I have provided a detailed specification of the project's purpose and scope, outlining the requirements and functionalities related to the food delivery system. This includes a technical overview of the system processes and user interface, as well as the user and system requirements that have been identified for the product. I have also identified any dependencies or constraints that may impact the development or implementation of the product, such as technical limitations or regulatory requirements.


### Week_4 -> State Diagram 
My job was to create the Order Processing State Diagram, which involved identifying the different states involved in processing an order, such as Order Received, Order Validated, Payment Confirmed, Food Preparation, and Order Ready.

After defining the states, I then identified the events that would trigger transitions between them, including Order Placed, Payment Received, Food Preparation Started, and Food Preparation Completed.

Finally, I added actions to each state, such as Validate Order, Confirm Payment, Start Food Preparation, and Mark Order as Ready, which represented the specific steps that would be taken during each stage of order processing.

Overall, the Order Processing State Diagram provides a clear and concise overview of the entire order processing workflow, from the time an order is received until it is ready for delivery, helping to ensure that the process is efficient and streamlined.

### Week_5 -> Activity and State Diagrams

* I created a Payment State Diagram for order payments. It has four states: Payment Initiated, Payment Processed, Payment Failed, and Payment Confirmed. Transitions are triggered by events: Payment Initiated, Payment Processed, Payment Failed, and Payment Confirmed. Actions include processing the payment and notifying the customer of the payment status.

* I have also created five activity diagrams, each representing a different set of activities. Here's a brief description of each activity diagram:

1. Firstly, the first activity diagram focuses on the customer onboarding process. It illustrates the sequence of steps involved in registering a new customer, including providing personal information, creating an account, and setting up preferences.

2. Secondly, the second activity diagram depicts the order processing workflow. It outlines the series of actions required to process an order, starting from receiving the order request, checking product availability, updating inventory, packaging the items, and finally shipping them.

3. Thirdly, the third activity diagram represents the payment gateway integration. It shows the steps involved in integrating a payment gateway into the system, including establishing a connection, validating payment details, processing the payment, and generating a payment confirmation.

4. Fourthly, the fourth activity diagram focuses on the customer support process. It outlines the steps followed when a customer submits a support request, including logging the request, assigning it to a support agent, investigating the issue, providing a resolution, and updating the ticket status.

5. Lastly, the fifth activity diagram illustrates the product return process. It depicts the sequence of activities involved in handling product returns, starting from receiving the return request, verifying the eligibility, issuing a return authorization, processing the return shipment, and initiating the refund.

These activity diagrams provide a visual representation of the respective processes, allowing for better understanding and analysis of the activities involved in each scenario.
### Week_6 -> Requirments

This week, I have  completed the requirement table as part of our collaborative effort with ERA. Together, we worked on developing functionalities 11 to 21, carefully assigning priority levels to each functionality through comments (1 denoting the highest priority, 2 denoting an important priority, and 3 denoting a relatively lower priority). Our focused dedication was directed towards the requirements table, covering sections 46 to 72.

### Week_7 -> Sequence Diagrams  & useCase tables
This week, my task was to create a set of sequence diagrams for various authentication and ordering processes. The sequence diagrams outline the step-by-step interactions between different participants, such as users, restaurant owners/managers, delivery persons, administrators, and the system

Sequence Diagram for Customer Authentication:

In the customer authentication sequence diagram, the user starts by entering their login information, consisting of a username and password.
The system then verifies the provided credentials and checks their validity. If the credentials are valid, the system grants access to the user and redirects them to the home page.
However, if the credentials are invalid, the system displays an error message indicating the invalid credentials, and the authentication process concludes.
Sequence Diagram for Restaurant Authentication:

The sequence diagram for restaurant authentication involves the restaurant owner/manager entering their login information, including a username and password.
The system verifies the credentials provided by the restaurant owner/manager and checks if they are valid.
If the credentials are valid, the system grants access to the restaurant owner/manager and redirects them to the restaurant management interface. In case of invalid credentials, an error message indicating the invalidity is displayed, and the sequence ends.
Sequence Diagram for Delivery Person Authentication:

The delivery person authentication sequence diagram illustrates the steps of the authentication process for a delivery person.
The delivery person enters their login information, comprising a username and password.
The system then verifies the credentials provided by the delivery person and checks their validity. If the credentials are valid, access is granted to the delivery person, who is then redirected to the delivery management interface. In case of invalid credentials, an error message is displayed, indicating the invalidity of the credentials.
Sequence Diagram for Administrator Authentication:

The sequence diagram for administrator authentication begins with the administrator entering their login information, which includes a username and password.
The system verifies the provided credentials and checks if they are valid.
If the credentials are valid, the system grants access to the administrator and redirects them to the admin dashboard. However, if the credentials are invalid, an error message indicating the invalid credentials is displayed, and the sequence concludes.
Sequence Diagram for Menu and Ordering System:

The sequence diagram showcases the interactions in a menu and ordering system, starting with the customer browsing available restaurants.
The customer selects a specific restaurant, and the system retrieves the menu of the selected restaurant.
The customer views the menu, selects items, adds them to the cart, proceeds to checkout, makes a payment, and the system verifies the payment and processes the order. Finally, the system sends an order confirmation to the customer, and the sequence ends.