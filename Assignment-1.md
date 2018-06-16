1)For any web application login, the user password need to be validated against database rules. For My UMKC web application following are the criteria for valid password:a. The password length should be in range 6-16 charactersb. Should have at least one numberc. Should have at least one special character in [$@!*]d. Should have at least one lowercase and at least one uppercase character
***
Here, we have used regular expressions to check for the conditions stated above and evaluated the user password accordingly
the result will are follows

![](https://github.com/sumithkumarEsap/Python/blob/master/Source/ASSIGNMENT-1/Documentation/password.png)

2. Write a Python function that accepts a sentence of words from user and display the following :a. Middle word b. Longest word in the sentence. Reverse all the words in sentence Sample input:
***
For this,we have first checked the length to decide the middle word i.e.,if it is odd then the middle word will be half way i.e.,len(a)/2,and for the longest word we have checked each word with the empty string and then updated the empty string with the longest word,finally for reversing we have reversed all items in list and joined them with whitespaces.
the result will are as:

![](https://github.com/sumithkumarEsap/Python/blob/master/Source/ASSIGNMENT-1/Documentation/Words.png)

3. Given a list of n number, write a Python program to find triplets in the list which gives the sum of zero.
***
Here,we have compared all the elements in the string to find the triplets which result in sumo f=of 0 if they are taken together,the result will be as follows:

![](https://github.com/sumithkumarEsap/Python/blob/master/Source/ASSIGNMENT-1/Documentation/Triplets.png)
4. Consider the following scenario. You have a list of students who are attending class "Python" and another list of students who are attending class "Web Application".Find the list of students who are attending both the classes. Also find the list of students who are not common in both the classes. Print the both lists.
***
we have used the inbuilt set functionalities in sets like union and intersections for finding the students who are in common or either in one of the class

![](https://github.com/sumithkumarEsap/Python/blob/master/Source/ASSIGNMENT-1/Documentation/sets.png)

5. Write a python program to create any one of the following management systems. You can also pick one of your own. a. Library Management System (e.g. classes Person, Student, Librarian, Book etc.)b. Airline Booking Reservation System (e.g. classes Flight, Person, Employee, Passenger etc.)c. Hotel Reservation System (e.g. classes Room, Occupants, Employee etc.)d. Student Enrollment System (e.g. classes Student, System, Grades etc.)e. Expense Tracker System (e.g. classes Expense, Transaction Category etc.)
***
created and implemented library management system by using all the stated condition and the results are as follows

![](https://github.com/sumithkumarEsap/Python/blob/master/Source/ASSIGNMENT-1/Documentation/Classes.png)

6. Using NumPy create random vector of size 15 having only Integers in the range 0-20. Write a program to find the most frequent item/value in the vector list. 

***
used numpy to generate random integers in range of 1,20 and counted the frequency and printed the highest frequency number

![](https://github.com/sumithkumarEsap/Python/blob/master/Source/ASSIGNMENT-1/Documentation/numpy.png)
