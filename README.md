<img width="862" height="608" alt="client_flow_chart" src="https://github.com/user-attachments/assets/1ddaf0f1-ce2e-4536-b49d-5771b627613f" />


**CLIENT SIDE**

* In client side we provide UI to the user to access the bank services.
* The **client.cpp** is the main program in client side.
* The **clientUtils.h** contains all the necessary functions to communicate with server(from establishing TCP connection to sending requests and receiving responses.
------------------------------------------------------------------------------------------------------------------------------------


<img width="1104" height="437" alt="server_flow_chart" src="https://github.com/user-attachments/assets/d538a214-8b33-44b2-a385-667293ec5c74" />


**SERVER SIDE**

* In server side we are maintaining the bussiness logic part and the database part of the application.
* There are three file in which we have written the bussiness logic code.

1. **admin.h** -> contain all the bussiness logic of admin like credit and debit balance of the customer.
2. **user.h** -> contain all the bussiness logic of customer like get available balance or mini statement.
3. **police.h** -> contain all the bussiness logic of police like get available balance of all the customer or get the mini statement of particular customer.

* There is also a **serverUtils.h** file which contain all the authentication part (LOGIN)

* **server.cpp** is the main file where the socket code is written, to accept the request of the client and provide the functionality according to the client type.


