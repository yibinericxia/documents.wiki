### Database Integrity

#### Integrity Constraints

The following integrity constraints types need considerations:

* Entity Integrity

PK for table cannot be null and should be unique. If sequence is used, its cache size should also need consideration

* Referential Integrity

FK must have a matching PK or it must be null (orphan row) if accepted. PK & FK have the same data type and are from the same domain. 

* Enterprise Integrity

The enterprise or semantic constraints are specific rules, such as the salary of an employee cannot exceed his/her manager's salary.