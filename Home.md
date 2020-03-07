Question: 

Create methods for adding a new customer, listing all the customers, updating a customer and deleting a customer.•Perform the exercise using Yargs Module.

Approach :
Created methods to add, list, update and delete a customer.

Input :
Add, List, Update and Remove commands.

Output :
Performs addition of customers, listing up customers available, removing the customers and updating the existing customers.

Code Explanation :

![]( https://github.com/HarikaGurram/Lab6/blob/master/1.png)
 
The above code is used to save the customers data into notes-data.json file.
 
![](https://github.com/HarikaGurram/Lab6/blob/master/2.png)

The above code is used to add customer details, and sends the variable note into notes.filter to check whether duplicates are available.
If duplicate doesn’t exist the it saves the note.

![](https://github.com/HarikaGurram/Lab6/blob/master/3.png)
 
The above code is used to check whether the given customer (Note) exits in the note list or not, and it fetches the notes accordingly.

![](https://github.com/HarikaGurram/Lab6/blob/master/4.png)
 
The above code is used to remove the customer with given customer ID, first it fetches all the notes and filter the given note, removes the given customer note and saves the remaining notes.

 ![](https://github.com/HarikaGurram/Lab6/blob/master/5.png)

the above code is used to display customer details like id , name and email.

![](https://github.com/HarikaGurram/Lab6/blob/master/13.PNG)

The above code is used to update the customer details with reference to customer ID

![](https://github.com/HarikaGurram/Lab6/blob/master/6.png) 

In the above code we use Yargs, which helps to build interactive command line tools, by parsing arguments and generating an elegant user interface.

 ![](https://github.com/HarikaGurram/Lab6/blob/master/7.png)

The above code is used to add a customer details like id, name and email, it stores the input values given into variable note .
If Note doesn’t exit, it adds a new note or else it displays a message Note already exits.

![](https://github.com/HarikaGurram/Lab6/blob/master/8.png)
 
The above code is used to read and remove the customer given by the user.
If the customer doesn’t exit, it displays “note not found”

![](https://github.com/HarikaGurram/Lab6/blob/master/9.png) 

The above command is used to add the customers.
Customer 1 details:1, Harika, harika@gmail.com
Customer 2 details: 2, Harika, sumanth@gmail.com
 
![](https://github.com/HarikaGurram/Lab6/blob/master/10.png)

The above command is used to list all the customers available.
Here the available customers are   
Customer 1  details:1, Harika, harika@gmail.com
Customer 2 details: 2, Harika, sumanth@gmail.com
 
![](https://github.com/HarikaGurram/Lab6/blob/master/11.png)

The above command is used to remove customer with id 2

![](https://github.com/HarikaGurram/Lab6/blob/master/12.png)
 
The above code list up the customers after removing customer with Id 2.

![](https://github.com/HarikaGurram/Lab6/blob/master/14.jpg)

The above command is used to update the customer details.








