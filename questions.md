# 1. Explain Mutable vs Immutable.

Mutable means user can change the value of the data and Immutable means user is not able to change data into our datatype.

# 2. List vs Tuple.

1. list
list is a mutable architacture and user can change / edit data , remove or add elements.

list={1,2,3,4}
here we can add element via add operation

list.add (5)

-> now we can print our list
print (list)
print updated list


2. tuple
tuple is immutable architacture and user is not able to change /edit data , remove or add data.

tuple=(1,2,3)

-> now we are not able to edit , add , remove data from tuple

-> we can change our data with some things like type conversion

list=list(tuple)
list.append(4)
tuple=tuple(list)
print(tuple)

-> output =(1,2,3,4)


# 3. Decorators
-> we can use decorators to modify class and its take as input a class and connect it to other class and we can use as change our function with aur requirements.

# 4. Generators
-> we can use generators as change or terminate our functions. also we can use yeild as generators.


# 5. Lambda
-> lambda is a fuction that allows you to find power of the value
for an example

Lambda x: x * 2
print((lambda x: x * 2)(5))
-> output is 10

# 6. Context Manager
-> contaxt manager is function that can understand connection with words
-> for example we can use "drinking water" here drinking is a contaxt which is gives us to understand the user can drink water and it is purify water so we can use it as drink.

# 7. GIL


# 8. Multithreading vs Multiprocessing
-> multithreading is useful for perform multiple tasks with indexing and user can process tasks as fifo (first in first out).

-> multiprocessing means user can perform multiple tasks at a time with parelal. Here user can process multiple tasks at single time and can save time for performing tasks.

# 9. Async Programming
-> Async programming can perform tasks at a same time and it can continue all tasks without any interruption.

# 10. Memory Management
-> memory management is a task for manage memory of the program. it cantain details of the memory and perform all tasks with proper memory allocation. it give refer to function , variable to user and it is useful for management of memory and program.

# 1. Request Lifecycle
-> request lifecycle means a request is "valid  till" . here user can set request lifecycle into some seconds and can terminate the request automatically after times.

# 2. Blueprints
-> blueprint is a part of development and we can make our software with proper chunks and we can re use it into our production. it is useful for manage large projects to do less coding.

# 3. Flask Context
-> flask contaxt is useful for manage our contaxt and can gives details of our contaxt.

# 4. SQLAlchemy Session
-> SQLAlchemy Session is useful for create , manage and delete sessions.it gives security into our website or software to manage sessions and manage dashboards and other things into sessions.

# 5. Flask Login
-> flask login can give security to authenticate.we can use flask login module to create simple log in with less coding.

# 6. JWT
-> jwt is json web tokens and we can provide security with jwt.when we found token we can give access to user to perform specific tasks.

# 7. CSRF
-> csrf is a technology that can provide security to preventing malicious website.

# 8. Flask-Migrate
-> flask migration is a useful part for website and data management.we can migrate table and add missing column without manually adding it.basically it is usefull for auto ma=igration and it can auto add missing column into our database.

# 9. Alembic
-> alembic is lightweight module and we can use it as migration.

# 10. Middleware
-> middleware is a variable and it can help to pointer to add database.we can use middleware as operator between data and databse.

# 1. Second Highest Salary
SELECT Salary From employee     /employee table selected and Salary column selected

ORDER BY Salary DESC    //sorting the Salary column with highest to lowest

LIMIT 1 OFFSET 1        // here limitation is going to 1 and offset is 1 because we are finding second highest salary

# 2. Nth Highest Salary
SELECT Salary From employee     /employee table selected and Salary column selected

ORDER BY Salary DESC    //sorting the Salary column with highest to lowest
LIMIT 1 OFFSET n-1        // here limitation is going to 1 and offset is n-1 because we are finding nth highest salary

# 3. Recursive Category Tree


# 4. Employee Hierarchy
CREATE TABLE Employees (                //creating employee table
    EmployeeID INT PRIMARY KEY,         //adding employee id
    Name VARCHAR(100),                  //adding employee name
    ManagerID INT,                      // adding manager id
    FOREIGN KEY (ManagerID) REFERENCES Employees(EmployeeID)
                                        //refered to manager id to connect employees with manager
);

# 5. Running Total
SELECT
    order_id,                           //selecting order id from 
                                        our orders table
    order_date,                         //selecting order date from 
                                        our orders table
    amount,                             //selecting order amount from 
                                        our orders table
    SUM(amount) OVER (ORDER BY order_date) AS running_total
                                        //creating total of our all orders
FROM
    orders;                             // orders table selected


# 6. Window Functions
# 7. Pivot
# 8. Index Optimization
-> index optimization is useful for creating and managing database with proper indexing and we can access it easily.






# Problem 1
a=[4,6,1,3,8,5,7] #sort it with loop
for i in range(len(a)):
    for j in range(i+1, len(a)):
        if a[i] > a[j]:
            a[i], a[j] = a[j], a[i]

len=len(a)
print("Second largest number is:", a[len-2])
print("Second smallest number is:", a[1])
med=(a[len//2] + a[(len-1)//2]) / 2
print("Median is:", med)
mode=a[0]
for i in range(1, len(a)):
    if a[i] == a[i-1]:
        mode = a[i]
print("Mode is:", mode)


# Problem 2
