# Company-ER-Daigram

## Company Data Storage Requirements

TECHIMPACKT:

The company is organized into branches. Each branch has a unique number, a name, and a particular employee who manages it.

The company makes it’s money by selling to clients. Each client has a name and a unique number to identify it.

The foundation of the company is it’s employees. Each employee has a name, birthday, sex, salary and a unique number.

An employee can work for one branch at a time, and each branch will be managed by one of the employees that work there. We’ll also want to keep track of when the current manager started as manager.

An employee can act as a supervisor for other employees at the branch, an employee may also act as the supervisor for employees at other branches. An employee can have at most one supervisor.

A branch may handle a number of clients, with each client having a name and a unique number to identify it. A single client may only be handled by one branch at a time.

Employees can work with clients controlled by their branch to sell them stuff. If nescessary multiple employees can work with the same client. We’ll want to keep track of how many dollars worth of stuff each employee sells to each client they work with.

Many branches will need to work with suppliers to buy inventory. For each supplier we’ll keep track of their name and the type of product they’re selling the branch. A single supplier may supply products to multiple branches.


#ER daigram
#<img width="1143" height="627" alt="1" src="https://github.com/user-attachments/assets/3512a855-1873-4390-a246-8f7236396994" />


Algorithm (ER to Schema Diagram)

* Step1:

mapping of Regular entity types---> For each regular entity type create a relation (table)that includes all the simple attributes of the entity 


* Step2:

mapping of weak entity types----> For each weak entity create a relation (table) that incudes all simple attributes of the weak entity.


* Step3:

Mapping of Binary 1 to 1 relationship types----> Include one side of the relationship as a foreign key in the other Favor total participation 


* Step4:

Mapping of binary 1:N relationship types----> Includes the 1 sides of primary key as a foreign key on the N side relation(table)


* Step5:

Mapping of Binary N :M relation types----> Create a new relation (table) whose primary key is a combination of both entries primary keys also include any relationship attributes

Daigram:

<img width="1143" height="627" alt="2" src="https://github.com/user-attachments/assets/23fb8dfa-5310-4e41-8e4d-4304ff3d9521" />



