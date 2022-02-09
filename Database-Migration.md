### Oracle to Postgres

1. SQL
> * nvl() -> coalesce()
> * sequence.nextval -> nextval('sequence')

2. Java PreparedStatement & ResultSet methods during Oracle CLOB/BLOB -> Postgres TEXT/BYTEA
> * use g(s)etCharacterStream() instead of g(s)etClob()
> * use g(s)etBinaryStream() instead of g(s)etBlob()

3. Need to use GROUP BY clause for any column in aggregate function or having functional dependency
> Any column in the aggregate function or having functional dependency used in SELECT list expression needs to put into the GROUP BY clause.

4. Automatic Type Conversions
> Oracle will do automatic conversion of datatype when it makes sense, for example when sql statement expects a number but gets a string and will issue an error if the string has non-numeric value. This implicit data conversion will impact the performance as the index on the column of conversion will not be used and performance could be hit badly, particularly in PL/SQL procedure.

> Postgres treats SQL as a type language strongly and takes the automatic conversion more seriously, so changes for correct datatype usage will happen in database migration.

### Debugging

1. Turn on the debug mode

2. Dump the HQL query string, such as query.unwrap(org.hibernate.Query.class).getQueryString() if you use JPA

3. Catch exception locally using try/catch 
