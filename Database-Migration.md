### Oracle to Postgres

1. SQL
> * nvl() -> coalesce()
> * sequence.nextval -> nextval('sequence')

2. Java PreparedStatement & ResultSet methods
> * use g(s)etCharacterStream() instead of g(s)etClob()
> * use g(s)etBinaryStream() instead of g(s)etBClob()

3. Automatic Type Conversions
> Oracle will do automatic conversion of datatype when it makes sense, for example when sql statement expects a number but gets a string and will issue an error if the string has non-numeric value. This implicit data conversion will impact the performance as the index on the column of conversion will not be used and performance could be hit badly, particularly in PL/SQL procedure.

> Postgres treats SQL as a type language strongly and takes the automatic conversion more seriously, so changes for correct datatype usage will happen in database migration.