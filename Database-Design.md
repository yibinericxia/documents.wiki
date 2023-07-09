## Relational Database

### Primary ID
The common way to use numerical sequence as primary id which is managed by database. For a clustered database and other horizontal scale sequence generator, coordination among all the nodes are required and that may impact the performance.

UUID becomes popular due to its global uniqueness. It has 5 segments and its size is 4 times larger than a sequence. Hibernate 4 and JPA 3.1 above provides UUID generation strategies, such as @GeneratedValue(strategy = GenerationType.UUID) in JPA, @GenericGenerator(name = "UUID", strategy = "org.hibernate.id.UUIDGenerator") or @UuidGenerator(style = Style.RANDOM/AUTO/TIME) which is based on IP & timestamp in Hibernate.

### Timestamp
Consideration:
* the application uses different database in different environment?
* multiple applications use the single database?

#### Database
```
@COLUMN(name = "created_date", columnDefinition = "TIMESTAMP DEFAULT CURRENT_TIMESTAMP)"
private Timestamp createdDate;
```

#### Use Hibernate with the VM timestamp like below:
```
@CreationTimestamp
@Temporal(TemporalType.TIMESTAMP)
@COLUMN(name = "created_date", nullable = false)
private Date createdDate;

@UpdateTimestamp
@Temporal(TemporalType.TIMESTAMP)
@COLUMN(name = "updated_date")
private Date updatedDate;
```

#### TypeScript
```
export interface MyEntity {
   
  CREATED_DATE: Date,
  UPDATED_DATE: Date,
  ...
}
```

### Database Integrity

#### Integrity Constraints

The following integrity constraints types need considerations:

* Entity Integrity

PK for table cannot be null and should be unique. If sequence is used, its cache size should also need consideration

* Referential Integrity

FK must have a matching PK or it must be null (orphan row) if accepted. PK & FK have the same data type and are from the same domain. 

* Enterprise Integrity

The enterprise or semantic constraints are specific rules, such as the salary of an employee cannot exceed his/her manager's salary.