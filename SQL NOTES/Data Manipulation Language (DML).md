The primary DML statements include:
- **SELECT** 
- **INSERT** 
- **UPDADTE** 
- **DELETE** 

# #►  **SELECT** 
To retrieve data from one or more columns of a table.
```
	/* syntax:
		SELECT 
			column1, 
			column2, 
			...  
		FROM 
			table_name 
		WHERE 
			condition;
	*/
	
	-- EXAMPLE:
	SELECT 
		FIRST_NAME,
		LAST_NAME,
		DEPARTMENT_ID 
	FROM 
		EMPLOYEES 
	WHERE 
		DEPARTMENT_ID = 10;
```

you can use the star (`*`) shorthand to return all columns of a table without specifying them explicitly:
```
	/* syntax:
		SELECT *  
		FROM 
			table_name 
		WHERE 
			condition;
	*/
	
	-- EXAMPLE:
	SELECT * 
	FROM 
		EMPLOYEES 
	WHERE 
		DEPARTMENT_ID = 10;
```

A column alias is a temporary column name that you assign to a column during the execution of a query.
```
	/* SYNTAX:
	column_name AS alias_name
	OR
	column_name alias_name
	OR
	column_name [AS] "alias name"
	*/
	
	-- EXAMPLE:
	SELECT 
		FIRST_NAME AS EMPLOYEE_FIRST_NAME,
		LAST_NAME 'EMPLOYEE_LAST_NAME',
		DEPARTMENT_ID AS "EMPLOYEE DEPARTMENT" 
	FROM 
		EMPLOYEES 
	WHERE 
		DEPARTMENT_ID = 10;
```
When querying data, you can transform it using an expression. For example you can retrieve the employees' salaries multiplied in 0.5 as employee bonus, as following:
```
	SELECT 
		FIRST_NAME AS EMPLOYEE_FIRST_NAME,
		LAST_NAME EMPLOYEE_LAST_NAME,
		DEPARTMENT_ID AS "EMPLOYEE DEPARTMENT",
		(SALARY * 0.5) "EMPLOYEE BONUS" 
	FROM 
		EMPLOYEES 
	WHERE 
		DEPARTMENT_ID = 10;
```

The ==SELECT DISTINCT== statement is used to return only distinct (different) values.
Inside a table, a column often contains many duplicate values; and sometimes you only want to list the different (distinct) values. In this case you need to use ==SELECT DISTINCT== statement, as following:
```
	SELECT DISTINCT DEPARTMENT_ID 
	FROM EMPLOYEES;
```

Oracle provide ==ROWNUM== clause To retrieve a specific number of records in the older version, and ==FETCH== clause since 12c release.
```
	SELECT *
	FROM EMPLOYEES
	FETCH NEXT 5 ROWS ONLY;
	
	-- OR IN 11G RELEASE OR OLDER
	
	SELECT *
	FROM EMPLOYEES
	WHERE ROWNUM <=4;
```

# #►  **INSERT** 
The ==INSERT INTO== statement is used to insert new records in a table.

Specify both the column names and the values to be inserted.
```
	/* syntax:
		INSERT INTO table_name (column1, column2, column3, ...)  
		VALUES (value1, value2, value3, ...);
	*/
		
	INSERT INTO employees (employee_id, name, salary)
	VALUES (1001, 'Ahmed', 6000);
```

type table name only and its values in order according to the columns.
```
	/* syntax:
		INSERT INTO table_name  
		VALUES (value1, value2, value3, ...);
	*/
		
	INSERT INTO employees
	VALUES (1002, 'Ahmed', to_date('1-11-2020', 'dd-mm-yyyy') , 6000);
```

To select data from a table and insert it into another table. To do it, you use the Oracle ==`INSERT INTO SELECT`== statement as follows:
```
	/* SYNTAX:
	INSERT INTO target_table (col1, col2, col3)
	SELECT col1,
	       col2,
	       col3
	FROM source_table
	WHERE condition;
	*/
	
	-- EXAMPLE:
	CREATE TABLE HR.EMP_COPY
	AS 
	SELECT * 
	FROM EMPLOYEES
	WHERE 1 != 1;
	
	INSERT INTO EMP_COPY
	SELECT * 
	FROM EMPLOYEES
	WHERE DEPARTMENT_ID IN (10, 20);
```



# #► **UPDATE** 
Modify Existing Data In a Table.
```
	/*  
	UPDATE [table-Name]
	SET [column-Name] = Value,
		[column-Name] = Value ],
		...
	[WHERE Condition];
	*/
	
	UPDATE employees
	SET salary = 7000
	WHERE employee_id = 1001;
```
# #► **DELETE** 
Remove Records From The Table.
```
	/* syntax:
		DELETE FROM _table_name_ WHERE _condition_;
	*/
	
	DELETE FROM employees WHERE employee_id = 1001;
```
