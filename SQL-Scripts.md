# Truncating Tables with Constraints

Run in batches:  First drop all constraints, then truncate all, then add all constraints back 

    SELECT 
    drop_constraints = 'ALTER TABLE '+s.name+'.'+t.name+' DROP CONSTRAINT '+f.name+';',
    truncate_tables = 'TRUNCATE TABLE '+s.name+'.'+t.name+';',
    add_constraints = 'ALTER TABLE '+s.name+'.'+t.name+' WITH CHECK '+ 
    		'ADD CONSTRAINT '+f.name+ 
    		' FOREIGN KEY( '+c.name+')'+
    		' REFERENCES '+rs.name+'.'+rt.name+' ('+rc.name+');'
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
    
    DELETE FROM CTE Where RowNumber > 1
    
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
