### Task: To explain baby name generator python program:
1.	First step is to take input from user as ‘g’ or ‘b’ for girl or boy.
2.	Next step is to validate the entered input using validateGender function (written in ‘InputValidator’ file).
3.	Similarly taking input from user for minimum length of names, maximum length of names, Markove model order, number of names to generate and validating them accordingly.
4.	Calling the main function ‘generateNewNames(minL,maxL,order,count,str(gender))’ present in the NameGenerator file which has been imported as ng.
5.	This function includes OccuranceMap. OccuranceMap is a map of map. Its keys are some chars based on the Markove order and its values are the map containing characters following the keys and the number of times they occur.
6.	The names are taken from namesBoys.txt and namesGirls.txt files
7.	And then building a list of names and append '_' to their beginning and end. For loops are used for looping through every name in the list and to loop through characters within a name to find the keys and their following chars. Later key existence condition is checked.This function output is stored in the ocurrenceMap
8.	Then a while loop with condition count greater than 0, is used for generating the desired number of names. Inside the while loop a variable name has been initialized with ‘_’ times markel order and another while loop has been used in which a function ‘generateNextChar(order,name, occuranceMap)’ is called which generates a new char based on what the current generated sequence of chars for the name are. Its value is stored in a variable called char.
9.	A simple method to retrieve the chars that follow a specific key is used.
10.	Then a list is built that contains every char that follows our key. The number of times they appear in the list depends on the number of times they appear after our key.
11.	Now that we have a list of candidate chars, we generate a random index to pick up a char. It's obvious that Chars with higher occurrence have higher chance of being picked
12.	By iterating through the loop char is added to the name variable. And unwanted characters are replaced with spaces.
