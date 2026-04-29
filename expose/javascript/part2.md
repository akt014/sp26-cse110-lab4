1. At line 12 it would print to the terminal the length of prices, "3". This is becasue the printing is not happening inside the for loop so it would only happen once when i >= prices.length. 
2. At line 13 it will print the content of discountedPrice, "150" which is the last item in the prices list multiplied by (1 - disount). So it would show how much the price of the last item in the list 'prices' would cost after discount. The variable is able to print because it is a var and the scope allows that.
3. The variable finalPrice would print the rounded price of the discounted price, "150"
4. The code would return a list of discounted prices, "[50, 100, 150]"
5. It would cause an error because i is not within the scope for line 12 because it is 'let'.
6. It would cause an error because discountedPrice is not in the scope of line 13 because it is in the for block with let keyword
7. finalPrice would be printed, "[50, 100, 150]". This would be printed because it is made with the same scope of line 14 with a let keyword in the same function. 
8. The code would return "[50, 100, 150]" because the discounted variable is made with let keyword in the same function as the return line. 
9. It would case an error because i is made with a const keyword so it is not in the same scope of line 11 since it was made in the for loop. 
10. It would print length, "3". Since it is a const variable and the length is constant, the use prints accurately.
11. This function would return discounted, "[50, 100, 150]" It would not be an empty list because javascript still allows values to be pushed to a const list. 
12. A. student.name
    B. student['Grad Year']
    C. student.greeting()
    D. student.['Favorite Teacher'].name
    E. student.courseLoad[0]
13. A. '32', This value is because the '3' is interpreted as a string so 2 is added to the string rather then mathmatically
    B. 1, subtraction is only for numbers so '3' becomes 3 and math is done
    C. 3, null is treated as 0 so 3 + 0
    D. '3null', '3' is treated as a string so null is concatenated
    E. 4, true is treated as 1 since it is a boolean so 1 + 3
    F. 0, both values are converted to numbers to be added, 0 + 0
    G. '3undefined', '3' is treated as a string so + causes concatenation for '3undefined'
    H. NaN, - is used between numbers so '3' becomes 3, but undefined does not have a numerical value so it causes NaN.
14. A. true, '2' is converted to a number so 2 > 1
    B. false, since they are both string its lexicographically compared so the statement evaluates '2' < '12' is false
    C. true, it is true since '2' becomes 2, the become equal
    D. false, === would check the value and type, since number does not equal string it is false 
    E. false, true would be converted to 1 since it is a boolean and 1 does not equal 2. 
    F. true, Boolean(2) evaluates to true so true == true is true since value and type match 
15. == and === are different since === checks if the value and type are the same, strict equality. Whereas, == only checks for if they are the same after attempting to make the types match.
16. [Code for 16](expose/javascript/part2-question16.js)
17. The result will be [ 2, 4, 6], this is because modifyArray is being called, everytime callback is used it uses doSomething which multiplies the number by 2. So the modifyArray is pushing the values after they are passed through callback which is doSomething. 
18. [Code for 18](expose/javascript/part2-question18.js)
19. To the terminal it prints:
    
    1
    4
    3
    2
    
    What is happening is with the numbers we can understand the order of execution. First printing console.log(1), then line 3 creates a 1 second delay before it is in queue, so line 4 has 0ms timer it is in Callback Queue and waits for it to be empty.Thus, line 5 executes before those 2 previously, console.log() occurs immediately. 