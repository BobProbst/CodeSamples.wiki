# Truncating Tables with FK Constraints

Run in batches:  First drop all constraints, then truncate all, then add all constraints back 

    SELECT 
    drop_constraints = 'ALTER TABLE '+QUOTENAME (s.name)+'.'+QUOTENAME (t.name)+' DROP CONSTRAINT '+QUOTENAME (f.name)+';',
    truncate_tables = 'TRUNCATE TABLE '+QUOTENAME (s.name)+'.'+QUOTENAME (t.name)+';',
    add_constraints = 'ALTER TABLE '+QUOTENAME (s.name)+'.'+QUOTENAME (t.name)+' WITH CHECK '+ 
    		'ADD CONSTRAINT '+QUOTENAME (f.name)+ 
    		' FOREIGN KEY( '+QUOTENAME (c.name)+')'+
    		' REFERENCES '+QUOTENAME (rs.name)+'.'+QUOTENAME (rt.name)+' ('+QUOTENAME (rc.name)+');'
    FROM sys.foreign_keys f
    	INNER JOIN sys.foreign_key_columns fkc 
    		ON (fkc.constraint_object_id = f.object_id)
    	INNER JOIN sys.tables t 
    		ON (t.object_id = fkc.parent_object_id)
    	INNER JOIN sys.schemas s 
    		ON (s.schema_id = t.schema_id)
    	INNER JOIN sys.columns c 
    		ON (c.object_id=fkc.parent_object_id AND c.column_id = fkc.parent_column_id)
    	INNER JOIN sys.tables rt 
    		ON (rt.object_id = fkc.referenced_object_id)
    	INNER JOIN sys.schemas rs 
    		ON (rs.schema_id = rt.schema_id)
    	INNER JOIN sys.columns rc 
    		ON (rc.object_id = fkc.referenced_object_id AND rc.column_id = fkc.referenced_column_id)

# Deduplicating SQL Table

    WITH CTE AS 
    ( 
    SELECT ROW_NUMBER() OVER 
    	(PARTITION BY account_dimension_id Order BY account_dimension_id ) AS RowNumber, 
    	account_dimension_id 
    FROM dbo.staging_FACT ) 
    
    --DELETE FROM CTE Where RowNumber > 1
    
    SELECT * FROM CTE Where RowNumber > 1

# Fixing Orphaned SQL Users

http://msdn.microsoft.com/en-us/library/ms175475.aspx

    --use this to identify orphans
    EXEC sp_change_users_login @Action='Report';
    
    --use this to correct them
    EXEC sp_change_users_login 
        @Action='update_one', 
        @UserNamePattern='LifeLockWeb', 
        @LoginName='LifeLockWeb';

# List all Synonyms in a Database

    create view [dbo].[vw_LIST_SYNONYMS]
    AS 
	SELECT
		synonym_schema = c.name,
		synonym_name = s.name, 
		server_name= COALESCE(PARSENAME(s.base_object_name,4),@@servername), 
		database_name=COALESCE(PARSENAME(s.base_object_name,3),DB_NAME(DB_ID())), 
		schema__name=COALESCE(PARSENAME(s.base_object_name,2),SCHEMA_NAME(SCHEMA_ID())), 
		object__name=PARSENAME(s.base_object_name,1),
		drop_statement = 'drop synonym '+ QUOTENAME (c.name)+'.'+QUOTENAME (s.name)+';',
		create_statement = 'create synonym '+ QUOTENAME (c.name)+'.'+QUOTENAME (s.name)+ ' for '+
					QUOTENAME (COALESCE(PARSENAME(s.base_object_name,4),@@servername))+'.'+
					QUOTENAME (COALESCE(PARSENAME(s.base_object_name,3),DB_NAME(DB_ID())))+'.'+
					QUOTENAME (COALESCE(PARSENAME(s.base_object_name,2),SCHEMA_NAME(SCHEMA_ID())))+'.'+
					QUOTENAME (PARSENAME(s.base_object_name,1))+';'
	FROM sys.synonyms s
	INNER JOIN sys.schemas c ON s.schema_id=c.schema_id

# Query Table Definitions

	SELECT SCHEMANAME = QUOTENAME (s.name),
		tablename = QUOTENAME (t.name),
		column_name = QUOTENAME (c.name),
		type = y.name,
	        precision = ISNULL(CAST(NULLIF(c.precision,0) AS INT), c.max_length),
	        c.scale
	FROM sys.tables t
	INNER JOIN sys.schemas s ON (t.schema_id=s.schema_id)
	INNER JOIN sys.columns c ON (c.object_id = t.object_id)
	INNER JOIN sys.types y ON (c.system_type_id = y.system_type_id)

# Query Table Size

	SELECT 
		t.NAME AS TableName,
		s.Name AS SchemaName,
		p.rows AS RowCounts,
		SUM(a.total_pages) * 8 AS TotalSpaceKB, 
		SUM(a.used_pages) * 8 AS UsedSpaceKB, 
		(SUM(a.total_pages) - SUM(a.used_pages)) * 8 AS UnusedSpaceKB
	FROM 
		sys.tables t
	INNER JOIN      
		sys.indexes i ON t.OBJECT_ID = i.object_id
	INNER JOIN 
		sys.partitions p ON i.object_id = p.OBJECT_ID AND i.index_id = p.index_id
	INNER JOIN 
		sys.allocation_units a ON p.partition_id = a.container_id
	LEFT OUTER JOIN 
		sys.schemas s ON t.schema_id = s.schema_id
	WHERE 
		t.NAME = 'SL_DDMAST'
	GROUP BY 
		t.Name, s.Name, p.Rows
	ORDER BY 
		t.Name

# Rename Indexes/Keys
You will need to supply the new name. 

	SELECT DISTINCT
			tablename = OBJECT_NAME(o.parent_object_id) ,
			constraint_type = o.type_desc ,
			schemaname = SCHEMA_NAME(o.schema_id) ,
			constraint_name = o.name ,
			def = COALESCE(chk.definition, df.definition, 'refers to table ' + OBJECT_NAME(fk.referenced_object_id), '') ,
			rename = 'EXEC sp_rename ''' + QUOTENAME(SCHEMA_NAME(o.schema_id)) + '.' + QUOTENAME(o.name) + ''', ' ,
			new_name = '''' + QUOTENAME(o.name) + ''';'
	FROM    sys.objects o
			LEFT JOIN sys.check_constraints chk ON chk.object_id = o.object_id
			LEFT JOIN sys.default_constraints df ON df.object_id = o.object_id
			LEFT JOIN sys.foreign_key_columns fk ON fk.constraint_object_id = o.object_id
	WHERE   o.type IN ( 'C', 'F', 'D', 'PK' )
	ORDER BY constraint_type ,
			tablename;

# Delete All Objects

	SELECT  'DROP VIEW ' + SCHEMA_NAME(schema_id) + '.' + QUOTENAME(name)
	FROM    sys.views
	UNION ALL
	SELECT  'DROP procedure ' + SCHEMA_NAME(schema_id) + '.' + QUOTENAME(name)
	FROM    sys.procedures
	UNION ALL
	SELECT  'DROP function ' + SCHEMA_NAME(schema_id) + '.' + QUOTENAME(name)
	FROM    sys.objects
	WHERE   type = 'fn'
	UNION ALL
	SELECT  'ALTER TABLE ' + QUOTENAME(SCHEMA_NAME(t.schema_id)) + '.' + QUOTENAME(t.name) + ' DROP CONSTRAINT ' + QUOTENAME(f.name) + ';'
	FROM    sys.foreign_keys f
			INNER JOIN sys.foreign_key_columns fkc ON ( fkc.constraint_object_id = f.object_id )
			INNER JOIN sys.tables t ON ( t.object_id = fkc.parent_object_id )
	UNION ALL
	SELECT  'DROP TABLE ' + SCHEMA_NAME(schema_id) + '.' + QUOTENAME(name)
	FROM    sys.tables
	UNION ALL
	SELECT  'drop schema ' + QUOTENAME(name)
	FROM    sys.schemas
	WHERE   principal_id = 1
			AND name <> 'dbo';