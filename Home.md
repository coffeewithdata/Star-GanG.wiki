Start GanG


Below is the topic converted in this github

1. Data Structure and Algorithm 
1. System Design and Database Design
1. Leadership principle 
1. Cloud computing ( AWS, GCP)



https://www.udemy.com/course/system-design-interview-prep/ 

https://github.com/Developer-Y/Scalable-Software-Architecture 

https://github.com/Developer-Y/technical-interviews 

https://github.com/jdsutton/Technical-Interview-Megarepo 

https://github.com/ankurchavda/SparkLearning#spark-learning-guide  

[Normalized vs denormalized table ](https://miro.medium.com/max/1236/1*kTcdlLdvq6pZUpsjKpifOg.png)


Normalized  table : 


Simple to update, less storage,  May need to join multiple table 

Denormalized table 
Fast and easy access without join, more storage, good for large data set with less update. Update is costly because many row need to be updated for one change



ACID : 
* Autoicity , 
* consistency( applying rules like primary key, consitraint,etc) ,  
* Isolation( implemented with locking mechanism ), 
* Durability

CAP theorem:
* Consistency 
* Availability 
* Partition- tolerance 

CA :  MySQL, RDBMS
CP : Hbase,MongoDB, Amazon DynomoDB
AP : Casandra

