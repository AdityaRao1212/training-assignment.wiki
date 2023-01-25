# For Loop:
In Java, for loop is similar to C and C++. It enables us to initialize the loop variable, check the condition, and increment/decrement in a single line of code. We use the for loop only when we know precisely the number of times, we want to execute the block of code.

* Syntax:
```
for(initialization, condition, increment/decrement) {    
//block of statements    
}    
```
![image](https://user-images.githubusercontent.com/72941052/214496244-1edc449f-98fc-4654-9ad2-477324f09cad.png)

# Enhanced for loop:
It is mainly used to traverse the array or collection elements. The advantage of the for-each loop is that it eliminates the possibility of bugs and makes the code more readable. It is known as the for-each loop because it traverses each element one by one.
* The drawback of the enhanced for loop is that it cannot traverse the elements in reverse order. Here, you do not have the option to skip any element because it does not work on an index basis. Moreover, you cannot traverse the odd or even elements only.
## Advantages:
* It makes the code more readable.
* It eliminates the possibility of programming errors.
Syntax:
```
for(data_type variable : array | collection){  
//body of for-each loop  
}  
```

# While loop:
The while loop is also used to iterate over the number of statements multiple times.
* However, if we don't know the number of iterations in advance, it is recommended to use a while loop. Unlike for loop, the initialization and increment/decrement doesn't take place inside the loop statement in the while loop.
* It is also known as the entry-controlled loop since the condition is checked at the start of the loop. If the condition is true, then the loop body will be executed; otherwise, the statements after the loop will be executed.
Syntax:
```
while(condition){    
//looping statements    
}    
```
![image](https://user-images.githubusercontent.com/72941052/214499905-4b23d35b-4bf8-4548-8343-4acbc9e0eff6.png)

# Switch:
Are similar to if-else-if statements. The switch statement contains multiple blocks of code called cases and a single case is executed based on the variable which is being switched. The switch statement is easier to use instead of if-else-if statements. It also enhances the readability of the program.
* The case variables can be int, short, byte, char, or enumeration. String type is also supported since version 7 of Java
* Cases cannot be duplicated
* Default statement is executed when any of the cases doesn't match the value of an expression. It is optional.
* Break statement terminates the switch block when the condition is satisfied.
* It is optional, if not used, the next case is executed.
* While using switch statements, we must notice that the case expression will be of the same type as the variable. However, it will also be a constant value.
Syntax:
```
switch (expression){  
    case value1:  
     statement1;  
     break;  
    .  
    .  
    .  
    case valueN:  
     statementN;  
     break;  
    default:  
     default statement;  
}  
```
# Do-While loop:
This loop checks the condition at the end of the loop after executing the loop statements. When the number of iterations is not known and we have to execute the loop at least once, we can use the do-while loop.
* It is also known as the exit-controlled loop since the condition is not checked in advance.
Syntax:
```
do     
{    
//statements    
} while (condition);    
```
![image](https://user-images.githubusercontent.com/72941052/214502408-b06cfa4f-5df9-4a54-bc60-faeac137787f.png)

# Break Statement:
As the name suggests, it is used to break the current flow of the program and transfer the control to the next statement outside a loop or switch statement. However, it breaks only the inner loop in the case of the nested loop. The break statement cannot be used independently in the Java program, i.e., it can only be written inside the loop or switch statement.

# Continue Statement:
The continue statement doesn't break the loop, whereas, it skips the specific part of the loop and jumps to the next iteration of the loop immediately.

# Labelled/Unlabelled Statements:
A label is a valid variable name that denotes the name of the loop to where the control of execution should jump. To label a loop, place the label before the loop with a colon at the end. Therefore, a loop with the label is called a labeled loop. In layman terms, we can say that label is nothing but to provide a name to a loop. It is a good habit to label a loop when using a nested loop. We can also use labels with continue and break statements.
* Syntax for labelled for loop:
```
labelname:    
for(initialization; condition; incr/decr)  
{    
//functionality of the loop    
}    
```
* Syntax for labelled while loop:
```
labelName:   
while ( ... )    
{  
//statements to execute  
}  
```






