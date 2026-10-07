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

	SELECT 
		   SCHEMANAME = QUOTENAME(s.name),
		   tablename = QUOTENAME(t.name),
		   column_name = QUOTENAME(c.name),
		   type = y.name,
		   precision = ISNULL(CAST(NULLIF(c.precision, 0) AS INT), c.max_length),
		   c.scale,
		   c.is_nullable,
		   field_def =  QUOTENAME(c.name) +' '
					+ CASE y.name
						   WHEN 'varchar' THEN
							   y.name + '(' + CAST(ISNULL(CAST(NULLIF(c.precision, 0) AS INT), c.max_length) AS VARCHAR)
							   + ') ' + IIF(c.is_nullable = 1, 'NULL', 'NOT NULL')
						   WHEN 'char' THEN
							   y.name + '(' + CAST(ISNULL(CAST(NULLIF(c.precision, 0) AS INT), c.max_length) AS VARCHAR)
							   + ') ' + IIF(c.is_nullable = 1, 'NULL', 'NOT NULL')
						   WHEN 'decimal' THEN
							   y.name + '(' + CAST(ISNULL(CAST(NULLIF(c.precision, 0) AS INT), c.max_length) AS VARCHAR) + ','
							   + CAST(c.scale AS VARCHAR) + ') ' + IIF(c.is_nullable = 1, 'NULL', 'NOT NULL')
						   WHEN 'numeric' THEN
							   y.name + '(' + CAST(ISNULL(CAST(NULLIF(c.precision, 0) AS INT), c.max_length) AS VARCHAR) + ','
							   + CAST(c.scale AS VARCHAR) + ') ' + IIF(c.is_nullable = 1, 'NULL', 'NOT NULL')
						   ELSE
							   y.name + IIF(c.is_nullable = 1, 'NULL', 'NOT NULL')
					   END
	FROM sys.tables t
		 INNER JOIN sys.schemas s ON (t.schema_id = s.schema_id)
		 INNER JOIN sys.columns c ON (c.object_id = t.object_id)
		 INNER JOIN sys.types y ON (c.system_type_id = y.system_type_id)
	ORDER BY c.column_id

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

# Query Database Size and Usage
    CREATE PROCEDURE [utility].[usp_DBSizing]
        @Granularity VARCHAR(10) = NULL,
        @Database_Name sysname = NULL
    AS
    DECLARE @SQL VARCHAR(5000);
    
    IF EXISTS (SELECT name FROM tempdb..sysobjects WHERE name = '##Results')
    BEGIN
        DROP TABLE ##Results;
    END;
    
    CREATE TABLE ##Results
    (
        [Database Name] sysname,
        [File Name] sysname,
        [Physical Name] NVARCHAR(260),
        [File Type] VARCHAR(4),
        [Total Size in Mb] INT,
        [Available Space in Mb] INT,
        [Growth Units] VARCHAR(15),
        [Max File Size in Mb] INT
    );
    
    SELECT @SQL
        = 'USE [?] INSERT INTO ##Results([Database Name], [File Name], [Physical Name],    
    [File Type], [Total Size in Mb], [Available Space in Mb],    
    [Growth Units], [Max File Size in Mb])    
    SELECT DB_NAME(),   
    [name] AS [File Name],    
    physical_name AS [Physical Name],    
    [File Type] =    
    CASE type   
    WHEN 0 THEN ''Data''' + 'WHEN 1 THEN ''Log'''
          + 'END,   
    [Total Size in Mb] =   
    CASE ceiling([size]/128)    
    WHEN 0 THEN 1   
    ELSE ceiling([size]/128)   
    END,   
    [Available Space in Mb] =    
    CASE ceiling([size]/128)   
    WHEN 0 THEN (1 - CAST(FILEPROPERTY([name], ''SpaceUsed'''
          + ') as int) /128)   
    ELSE (([size]/128) - CAST(FILEPROPERTY([name], ''SpaceUsed'''
          + ') as int) /128)   
    END,   
    [Growth Units]  =    
    CASE [is_percent_growth]    
    WHEN 1 THEN CAST(growth AS varchar(20)) + ''%''' + 'ELSE CAST(growth*8/1024 AS varchar(20)) + ''Mb'''
          + 'END,   
    [Max File Size in Mb] =    
    CASE [max_size]   
    WHEN -1 THEN NULL   
    WHEN 268435456 THEN NULL   
    ELSE [max_size]   
    END   
    FROM sys.database_files   
    ORDER BY [File Type], [file_id]';
    
    --Print the command to be issued against all databases   
    PRINT @SQL;
    
    --Run the command against each database   
    EXEC sp_MSforeachdb @SQL;
    
    --UPDATE ##Results SET [Free Space %] = [Available Space in Mb]/[Total Size in Mb] * 100   
    
    --Return the Results   
    --If @Database_Name is NULL:   
    IF @Database_Name IS NULL
    BEGIN
        IF @Granularity = 'Database'
        BEGIN
            SELECT T.[Database Name],
                   T.[Total Size in Mb] AS [DB Size (Mb)],
                   T.[Available Space in Mb] AS [DB Free (Mb)],
                   T.[Consumed Space in Mb] AS [DB Used (Mb)],
                   D.[Total Size in Mb] AS [Data Size (Mb)],
                   D.[Available Space in Mb] AS [Data Free (Mb)],
                   D.[Consumed Space in Mb] AS [Data Used (Mb)],
                   CEILING (CAST(D.[Available Space in Mb] AS DECIMAL(10, 1)) / D.[Total Size in Mb] * 100) AS [Data Free %],
                   L.[Total Size in Mb] AS [Log Size (Mb)],
                   L.[Available Space in Mb] AS [Log Free (Mb)],
                   L.[Consumed Space in Mb] AS [Log Used (Mb)],
                   CEILING (CAST(L.[Available Space in Mb] AS DECIMAL(10, 1)) / L.[Total Size in Mb] * 100) AS [Log  Free %]
            FROM
            (
                SELECT [Database Name],
                       SUM ([Total Size in Mb]) AS [Total Size in Mb],
                       SUM ([Available Space in Mb]) AS [Available Space in Mb],
                       SUM ([Total Size in Mb] - [Available Space in Mb]) AS [Consumed Space in Mb]
                FROM ##Results
                GROUP BY [Database Name]
            ) AS T
            INNER JOIN
            (
                SELECT [Database Name],
                       SUM ([Total Size in Mb]) AS [Total Size in Mb],
                       SUM ([Available Space in Mb]) AS [Available Space in Mb],
                       SUM ([Total Size in Mb] - [Available Space in Mb]) AS [Consumed Space in Mb]
                FROM ##Results
                WHERE ##Results.[File Type] = 'Data'
                GROUP BY [Database Name]
            ) AS D
                ON T.[Database Name] = D.[Databasse Name]
            INNER JOIN
            (
                SELECT [Database Name],
                       SUM ([Total Size in Mb]) AS [Total Size in Mb],
                       SUM ([Available Space in Mb]) AS [Available Space in Mb],
                       SUM ([Total Size in Mb] - [Available Space in Mb]) AS [Consumed Space in Mb]
                FROM ##Results
                WHERE ##Results.[File Type] = 'Log'
                GROUP BY [Database Name]
            ) AS L
                ON T.[Database Name] = L.[Database Name]
            ORDER BY D.[Database Name];
        END;
        ELSE
        BEGIN
            SELECT [Database Name],
                   [File Name],
                   [Physical Name],
                   [File Type],
                   [Total Size in Mb] AS [DB Size (Mb)],
                   [Available Space in Mb] AS [DB Free (Mb)],
                   CEILING (CAST([Available Space in Mb] AS DECIMAL(10, 1)) / [Total Size in Mb] * 100) AS [Free Space %],
                   [Growth Units],
                   [Max File Size in Mb] AS [Grow Max Size (Mb)]
            FROM ##Results;
        END;
    END;
    
    --Return the Results   
    --If @Database_Name is provided   
    ELSE
    BEGIN
        IF @Granularity = 'Database'
        BEGIN
            SELECT T.[Database Name],
                   T.[Total Size in Mb] AS [DB Size (Mb)],
                   T.[Available Space in Mb] AS [DB Free (Mb)],
                   T.[Consumed Space in Mb] AS [DB Used (Mb)],
                   D.[Total Size in Mb] AS [Data Size (Mb)],
                   D.[Available Space in Mb] AS [Data Free (Mb)],
                   D.[Consumed Space in Mb] AS [Data Used (Mb)],
                   CEILING (CAST(D.[Available Space in Mb] AS DECIMAL(10, 1)) / D.[Total Size in Mb] * 100) AS [Data Free %],
                   L.[Total Size in Mb] AS [Log Size (Mb)],
                   L.[Available Space in Mb] AS [Log Free (Mb)],
                   L.[Consumed Space in Mb] AS [Log Used (Mb)],
                   CEILING (CAST(L.[Available Space in Mb] AS DECIMAL(10, 1)) / L.[Total Size in Mb] * 100) AS [Log  Free %]
            FROM
            (
                SELECT [Database Name],
                       SUM ([Total Size in Mb]) AS [Total Size in Mb],
                       SUM ([Available Space in Mb]) AS [Available Space in Mb],
                       SUM ([Total Size in Mb] - [Available Space in Mb]) AS [Consumed Space in Mb]
                FROM ##Results
                WHERE [Database Name] = @Database_Name
                GROUP BY [Database Name]
            ) AS T
            INNER JOIN
            (
                SELECT [Database Name],
                       SUM ([Total Size in Mb]) AS [Total Size in Mb],
                       SUM ([Available Space in Mb]) AS [Available Space in Mb],
                       SUM ([Total Size in Mb] - [Available Space in Mb]) AS [Consumed Space in Mb]
                FROM ##Results
                WHERE ##Results.[File Type] = 'Data'
                      AND [Database Name] = @Database_Name
                GROUP BY [Database Name]
            ) AS D
                ON T.[Database Name] = D.[Database Name]
            INNER JOIN
            (
                SELECT [Database Name],
                       SUM ([Total Size in Mb]) AS [Total Size in Mb],
                       SUM ([Available Space in Mb]) AS [Available Space in Mb],
                       SUM ([Total Size in Mb] - [Available Space in Mb]) AS [Consumed Space in Mb]
                FROM ##Results
                WHERE ##Results.[File Type] = 'Log'
                      AND [Database Name] = @Database_Name
                GROUP BY [Database Name]
            ) AS L
                ON T.[Database Name] = L.[Database Name]
            ORDER BY D.[Database Name];
        END;
        ELSE
        BEGIN
            SELECT [Database Name],
                   [File Name],
                   [Physical Name],
                   [File Type],
                   [Total Size in Mb] AS [DB Size (Mb)],
                   [Available Space in Mb] AS [DB Free (Mb)],
                   CEILING (CAST([Available Space in Mb] AS DECIMAL(10, 1)) / [Total Size in Mb] * 100) AS [Free Space %],
                   [Growth Units],
                   [Max File Size in Mb] AS [Grow Max Size (Mb)]
            FROM ##Results
            WHERE [Database Name] = @Database_Name;
        END;
    END;
    DROP TABLE ##Results;
    
    GO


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

# Testing for Federal Holidays
	CREATE FUNCTION [dbo].[f_is_Holiday]
		(@test_date AS DATE)
	RETURNS BIT
	AS BEGIN

		DECLARE @retval BIT = 0

		DECLARE @ref_date DATE
		DECLARE @ref_date_dow INT

		SELECT  @ref_date = CASE MONTH(@test_date)
							  WHEN 1 THEN '1/1/' + CAST(YEAR(@test_date) AS VARCHAR)
							  WHEN 2 THEN '2/1/' + CAST(YEAR(@test_date) AS VARCHAR)
							  WHEN 5 THEN '5/31/' + CAST(YEAR(@test_date) AS VARCHAR)
							  WHEN 6 THEN '6/19/' + CAST(YEAR(@test_date) AS VARCHAR)
							  WHEN 7 THEN '7/4/' + CAST(YEAR(@test_date) AS VARCHAR)
							  WHEN 9 THEN '9/1/' + CAST(YEAR(@test_date) AS VARCHAR)
							  WHEN 10 THEN '10/1/' + CAST(YEAR(@test_date) AS VARCHAR)
							  WHEN 11 THEN '11/1/' + CAST(YEAR(@test_date) AS VARCHAR)
							  WHEN 12 THEN '12/25/' + CAST(YEAR(@test_date) AS VARCHAR)
							END

		IF @ref_date IS NOT NULL
		BEGIN
			SET @ref_date_dow = DATEPART(dw, @ref_date)

			IF @test_date IN (
				SELECT DATEADD(DAY, CASE @ref_date_dow WHEN 1 THEN 1 ELSE 0 END, @ref_date) WHERE MONTH(@test_date) = 1 UNION --New Year's Day  1/1/yyyy (if sunday then monday)
				SELECT DATEADD(DAY, (9-@ref_date_dow)+CASE WHEN @ref_date_dow IN (1,2) THEN 7 ELSE 14 END  ,@ref_date) WHERE MONTH(@test_date) = 1 UNION   --Martin Luther King, Jr. Day  3rd Monday in January
				SELECT DATEADD(DAY, (9-@ref_date_dow)+CASE WHEN @ref_date_dow IN (1,2) THEN 7 ELSE 14 END  ,@ref_date) WHERE MONTH(@test_date) = 2 UNION  --Presidents' Day  3rd Monday in February
				SELECT DATEADD(DAY, CASE WHEN @ref_date_dow = 1 THEN -6 ELSE 2-@ref_date_dow END,@ref_date) WHERE MONTH(@test_date) = 5 UNION --Memorial Day  Last Monday in May
				SELECT DATEADD(DAY, CASE @ref_date_dow WHEN 1 THEN 1 WHEN 7 THEN -1 ELSE 0 END,@ref_date) WHERE MONTH(@test_date) = 6 AND YEAR(@test_date) >= 2022 UNION  --Juneteenth  6/19 - if Saturday then Friday, if Sunday then Monday
				SELECT DATEADD(DAY, CASE @ref_date_dow WHEN 1 THEN 1 ELSE 0 END, @ref_date) WHERE MONTH(@test_date) = 7 UNION --Independence Day  7/4/yyyy (if sunday then monday)
				SELECT DATEADD(DAY, (9-@ref_date_dow)+CASE WHEN @ref_date_dow IN (1,2) THEN -7 ELSE 0 END  ,@ref_date) WHERE MONTH(@test_date) = 9 UNION  --Labor Day  1st Monday in Sept
				SELECT DATEADD(DAY, (9-@ref_date_dow)+CASE WHEN @ref_date_dow IN (1,2) THEN 0 ELSE 7 END, @ref_date) WHERE MONTH(@test_date) = 10 UNION   --Columbus Day 2nd Monday in Oct
				SELECT DATEADD(DAY, CASE DATEPART(dw,DATEADD(d,10,@ref_date)) WHEN 1 THEN 1 ELSE 0 END, DATEADD(d,10,@ref_date)) WHERE MONTH(@test_date) = 11 UNION   --Veterans' Day  11/11 (if sunday then monday)
				SELECT DATEADD(DAY, (5-@ref_date_dow) + CASE WHEN @ref_date_dow <=5 THEN 21 ELSE 28 END, @ref_date) WHERE MONTH(@test_date) = 11 UNION    --Thanksgiving Day  4th Thursday in November
				SELECT DATEADD(DAY, CASE @ref_date_dow WHEN 1 THEN 1 ELSE 0 END, @ref_date) WHERE MONTH(@test_date) = 12  --Christmas Day  12/25  (if sunday then monday)

			) 
				SET @retval = 1
		END

		RETURN @retval

	END
	GO

	CREATE FUNCTION dbo.f_Last_Processing_Day_of_Prior_Month
		(@test_date AS date)
	RETURNS DATE
	AS BEGIN
		DECLARE @pm DATE

		--get last day of prior month
		SET @pm = DATEADD(DAY,-1*DAY(@test_date),@test_date)

		--subtract a day until the date isn't a holiday or weekend
		WHILE dbo.f_is_Holiday(@pm) = 1 or DATEPART(WEEKDAY,@pm) IN (1,7)
			SET @pm = DATEADD(DAY,-1,@pm)

		RETURN @pm
	END
	GO

# Query Object Dependencies 
	CREATE TABLE [dbo].[Table_Dependencies](
		[objectname] [varchar](max) NOT NULL,
		[referenced_by] [nvarchar](max) NULL,
		[type_desc] [nvarchar](60) NULL
	) 
	go

	SELECT SCHEMA_NAME(schema_id)+'.'+name,
	'INSERT INTO dbo.Table_Dependencies 
	SELECT objectname = '''+SCHEMA_NAME(schema_id)+'.'+name+''',
		referenced_by = referencing_schema_name+''.''+ referencing_entity_name,
		type_desc 
	FROM sys.dm_sql_referencing_entities ('''+SCHEMA_NAME(schema_id)+'.'+name+''', ''OBJECT'') 
	LEFT join sys.objects ON referencing_id = OBJECT_ID;'
	 FROM sys.tables

	--Query Column Dependencies 
	SELECT SchemaName = SCHEMA_NAME(t.schema_id),
		tablename =  (t.name),
		column_name =  (c.name),
		referenced_by  = ISNULL(SCHEMA_NAME(o.schema_id)+'.'+o.name ,'Nothing'),
		ref_type = ISNULL(o.type_desc,'') 
	FROM sys.tables t
	INNER JOIN sys.columns c ON (c.object_id = t.object_id)
	left JOIN sys.sql_expression_dependencies ON t.object_id = referenced_id 
		AND CHARINDEX(c.name,OBJECT_DEFINITION(referencing_id)) <> 0
	left JOIN sys.objects o ON o.object_id = referencing_id
	
	--finding cross-database dependencies
	SELECT 
		OBJECT_NAME (referencing_id) AS referencing_object, 
		referencing_type = o.type_desc, 
		referenced_server_name = ISNULL(referenced_server_name,@@SERVERNAME),
		referenced_database_name, 
		 referenced_schema_name,	
		 referenced_entity_name		 
	FROM sys.sql_expression_dependencies
	INNER JOIN sys.objects o ON referencing_id = o.object_id
	WHERE NULLIF(referenced_database_name,DB_NAME()) IS NOT NULL
		  AND is_ambiguous = 0;

# Identify Missing Indexes
	    SELECT   objectname = SCHEMA_NAME(sys.objects.schema_id) + '.' + sys.objects.name ,
    			( avg_total_user_cost * avg_user_impact ) * ( user_seeks + user_scans ) AS Impact ,
    			'CREATE NONCLUSTERED INDEX ix_' + SCHEMA_NAME(sys.objects.schema_id) + '_' + sys.objects.name + '_IndexName ON ' + 
    			SCHEMA_NAME(sys.objects.schema_id) + '.' + sys.objects.name COLLATE DATABASE_DEFAULT + ' ( ' + ISNULL(mid.equality_columns, '') + 
    				CASE WHEN mid.inequality_columns IS NULL THEN ''
    					ELSE CASE WHEN mid.equality_columns IS NULL THEN ''
    								ELSE ','
    						END + mid.inequality_columns
    				END + ' ) ' + CASE WHEN mid.included_columns IS NULL THEN ''
    									ELSE 'INCLUDE (' + mid.included_columns + ')'
    							END + ';' AS CreateIndexStatement ,
    			mid.equality_columns ,
    			mid.inequality_columns ,
    			mid.included_columns
    FROM     sys.dm_db_missing_index_group_stats AS migs
    			INNER JOIN sys.dm_db_missing_index_groups AS mig ON migs.group_handle = mig.index_group_handle
    			INNER JOIN sys.dm_db_missing_index_details AS mid ON mig.index_handle = mid.index_handle
    																AND mid.database_id = DB_ID()
    			INNER JOIN sys.objects WITH ( NOLOCK ) ON mid.object_id = sys.objects.object_id
    WHERE    ( migs.group_handle IN (   SELECT   TOP ( 500 ) group_handle
    									FROM     sys.dm_db_missing_index_group_stats WITH ( NOLOCK )
    									ORDER BY ( avg_total_user_cost * avg_user_impact ) * ( user_seeks + user_scans ) DESC ))
    			AND OBJECTPROPERTY(sys.objects.object_id, 'isusertable') = 1
    ORDER BY 2 DESC ,
    			3 DESC;

# Query SSISDB for Performance Stats
	SELECT   e.execution_id ,
			 e.folder_name,
			 e.project_name ,
			 e.package_name ,
			 e.project_lsn ,
			 e.status ,
			 status_desc = CASE e.status
								WHEN 1 THEN 'Created'
								WHEN 2 THEN 'Running'
								WHEN 3 THEN 'Cancelled'
								WHEN 4 THEN 'Failed'
								WHEN 5 THEN 'Pending'
								WHEN 6 THEN 'Ended Unexpectedly'
								WHEN 7 THEN 'Succeeded'
								WHEN 8 THEN 'Stopping'
								WHEN 9 THEN 'Completed'
								ELSE 'Unknown: '+CAST(e.status AS varchar)
						   END ,
			 e.start_time ,
			 e.end_time ,
			 elapsed_time_min = DATEDIFF(mi, e.start_time, e.end_time)
			 ,e.server_name
			 ,e.machine_name
			 ,e.executed_as_name
	FROM     catalog.executions e
	ORDER BY e.execution_id DESC

	DECLARE @execution_id BIGINT = NULL

	SELECT e2.execution_id ,
		   b.execution_path ,
		   b.message_source_name ,
		   pre_message_time = b.message_time ,
		   post_message_time = e.message_time ,
		   elapsed_time_min = DATEDIFF(mi, b.message_time, COALESCE(e.message_time, SYSDATETIMEOFFSET())) ,
		   r.message ,
		   ROWs = CAST(NULL AS BIGINT)
	FROM   (   SELECT em.operation_id ,
					  em.package_name ,
					  em.message_source_id ,
					  em.execution_path ,
					  em.message_source_name ,
					  em.message_time ,
					  em.package_path
			   FROM   catalog.event_messages em
			   WHERE  em.event_name IN ( 'OnPreExecute' )
		   ) AS b
		   LEFT JOIN (   SELECT em.operation_id ,
								em.package_name ,
								em.message_source_id ,
								em.execution_path ,
								em.message_time
						 FROM   catalog.event_messages em
						 WHERE  em.event_name IN ( 'OnPostExecute' )
					 ) AS e ON b.operation_id = e.operation_id
							   AND b.package_name = e.package_name
							   AND b.message_source_id = e.message_source_id
							   AND b.[execution_path] = e.[execution_path]
		   LEFT JOIN (   SELECT em.operation_id ,
								em.package_name ,
								em.message_source_id ,
								em.execution_path ,
								em.message
						 FROM   catalog.event_messages em
						 WHERE  em.message LIKE '% wrote % rows%'
					 ) AS r ON r.operation_id = b.operation_id
							   AND r.package_name = b.package_name
							   AND r.message_source_id = b.message_source_id
							   AND r.execution_path = b.execution_path
		   INNER JOIN [catalog].executions e2 ON b.operation_id = e2.execution_id
	WHERE  e2.execution_id = @execution_id
	UNION ALL
	SELECT e2.execution_id ,
		   err.execution_path ,
		   err.message_source_name ,
		   err.message_time ,
		   NULL ,
		   NULL ,
		   err.message ,
		   NULL
	FROM   [catalog].executions e2
		   INNER JOIN (   SELECT em.operation_id ,
								 em.package_name ,
								 em.package_path ,
								 em.message_source_name ,
								 em.execution_path ,
								 Message = em.event_name +'::'+ em.message ,
								 em.message_time
						  FROM   catalog.event_messages em
						  WHERE  em.event_name IN ( 'OnError', 'OnWarning' )
					  ) AS err ON err.operation_id = e2.execution_id
	WHERE  e2.execution_id = @execution_id
	ORDER BY 4

# Query SSRS Usage
https://thesqlpro.com/2012/07/09/ssrs-report-usage-statistics/

	USE ReportServer
	GO

	SELECT   EL.UserName ,
			 C.Path ,
			 C.Name ,
			 times_accessed = COUNT(1) ,
			 last_date_Accessed = MAX(CAST(EL.TimeStart AS DATE))
	FROM     ReportServer.dbo.ExecutionLog ( NOLOCK ) EL
			 INNER JOIN ReportServer.dbo.Catalog ( NOLOCK ) C ON EL.ReportID = C.ItemID
	GROUP BY EL.UserName ,
			 C.Name ,
			 C.Path
	ORDER BY C.Path ,
			 C.Name;

# Generate List of Dates
Also works with numbers

	DECLARE @testdate DATE = GETDATE()
	DECLARE @startdate DATE  --first day of current month
	DECLARE @enddate DATE	--last day of current month

	SET @startdate = DATEADD(DAY,-1*DAY(@testdate)+1,@testdate)
	SET @enddate = DATEADD(DAY,-1*DAY(DATEADD(MONTH,1,@testdate)),DATEADD(MONTH,1,@testdate))

	PRINT @testdate
	PRINT @startdate
	PRINT @enddate

	;WITH gen AS (
		SELECT @startdate AS d
		UNION ALL
		SELECT DATEADD(DAY,1,d) FROM gen WHERE DATEADD(DAY,1,d)<=@enddate
	)
	SELECT d
	FROM gen
	option (maxrecursion 10000)

# Create Unique Constraint with Nullable Columns
Not ideal - use PK/AK when possible

	CREATE UNIQUE NONCLUSTERED INDEX uidx_Manual_StatusGroup
	ON Manual.StatusGroup(JhaBankid,Statuscode,ShadowStatus)
	WHERE ShadowStatus IS NOT NULL;

# Search SQL Object Text
	SELECT DISTINCT
	       o.name AS Object_Name,
	       o.type_desc
	  FROM sys.sql_modules m
	       INNER JOIN
	       sys.objects o
	         ON m.object_id = o.object_id
	 WHERE m.definition Like '%text%';

# FFB Performance Query
	USE DBAUtility
	GO
	EXEC dbo.sp_WhoIsActive @get_plans = 1

# Drop Query Plans & Refresh Stats
    Declare @dbid int = db_ID() 
    DBCC FLUSHPROCINDB (@dbId)
    go
    
    exec sys.sp_updatestats

# View all SET options
    DECLARE @options INT
    SELECT @options = @@OPTIONS
    
    PRINT @options
    IF ( (1 & @options) = 1 ) PRINT 'DISABLE_DEF_CNST_CHK' 
    IF ( (2 & @options) = 2 ) PRINT 'IMPLICIT_TRANSACTIONS' 
    IF ( (4 & @options) = 4 ) PRINT 'CURSOR_CLOSE_ON_COMMIT' 
    IF ( (8 & @options) = 8 ) PRINT 'ANSI_WARNINGS' 
    IF ( (16 & @options) = 16 ) PRINT 'ANSI_PADDING' 
    IF ( (32 & @options) = 32 ) PRINT 'ANSI_NULLS' 
    IF ( (64 & @options) = 64 ) PRINT 'ARITHABORT' 
    IF ( (128 & @options) = 128 ) PRINT 'ARITHIGNORE'
    IF ( (256 & @options) = 256 ) PRINT 'QUOTED_IDENTIFIER' 
    IF ( (512 & @options) = 512 ) PRINT 'NOCOUNT' 
    IF ( (1024 & @options) = 1024 ) PRINT 'ANSI_NULL_DFLT_ON' 
    IF ( (2048 & @options) = 2048 ) PRINT 'ANSI_NULL_DFLT_OFF' 
    IF ( (4096 & @options) = 4096 ) PRINT 'CONCAT_NULL_YIELDS_NULL' 
    IF ( (8192 & @options) = 8192 ) PRINT 'NUMERIC_ROUNDABORT' 
    IF ( (16384 & @options) = 16384 ) PRINT 'XACT_ABORT'

# List All Indexes for a Table
	DECLARE @SchemaName sysname = 'Customer';
	DECLARE @TableName sysname = 'CustomerSnapshot';

	SELECT s.name AS SchemaName,
		   t.name AS TableName,
		   i.name AS IndexName,
		   i.index_id,
		   i.type_desc AS IndexType,
		   i.is_unique,
		   i.is_primary_key,
		   i.is_unique_constraint,
		   i.has_filter,
		   i.filter_definition,
		   KeyColumns = STUFF(
								 (
									 SELECT ', ' + c.name + CASE
																WHEN ic.is_descending_key = 1 THEN
																	' DESC'
																ELSE
																	' ASC'
															END
									 FROM sys.index_columns ic
										 INNER JOIN sys.columns c
											 ON c.object_id = ic.object_id
												AND c.column_id = ic.column_id
									 WHERE ic.object_id = i.object_id
										   AND ic.index_id = i.index_id
										   AND ic.is_included_column = 0
									 ORDER BY ic.key_ordinal
									 FOR XML PATH(''), TYPE
								 ).value('.', 'nvarchar(max)'),
								 1,
								 2,
								 ''
							 ),
		   IncludedColumns = STUFF(
									  (
										  SELECT ', ' + c.name
										  FROM sys.index_columns ic
											  INNER JOIN sys.columns c
												  ON c.object_id = ic.object_id
													 AND c.column_id = ic.column_id
										  WHERE ic.object_id = i.object_id
												AND ic.index_id = i.index_id
												AND ic.is_included_column = 1
										  ORDER BY ic.index_column_id
										  FOR XML PATH(''), TYPE
									  ).value('.', 'nvarchar(max)'),
									  1,
									  2,
									  ''
								  )
	FROM sys.indexes i
		INNER JOIN sys.tables t
			ON t.object_id = i.object_id
		INNER JOIN sys.schemas s
			ON s.schema_id = t.schema_id
	WHERE s.name = @SchemaName
		  AND t.name = @TableName
		  AND i.index_id > 0
	ORDER BY i.index_id;

# Drop and Create All Indexes

	SELECT A.[object_id],
	   OBJECT_NAME(A.[object_id]) AS Table_Name,
	   A.index_id,
	   A.[name] AS Index_Name,
	   CAST(CASE
				WHEN A.type = 1
					 AND is_unique = 1 THEN
					'Create Unique Clustered Index '
				WHEN A.type = 1
					 AND is_unique = 0 THEN
					'Create Clustered Index '
				WHEN A.type = 2
					 AND is_unique = 1 THEN
					'Create Unique NonClustered Index '
				WHEN A.type = 2
					 AND is_unique = 0 THEN
					'Create NonClustered Index '
			END + QUOTENAME(A.[name]) + ' On ' + QUOTENAME(S.name) + '.' + QUOTENAME(OBJECT_NAME(A.[object_id])) + ' ('
			+ STUFF(
			  (
				  SELECT ',[' + COL_NAME(A.[object_id], C.column_id) + CASE
																		   WHEN C.is_descending_key = 1 THEN
																			   '] Desc'
																		   ELSE
																			   '] Asc'
																	   END
				  FROM sys.index_columns C WITH (NOLOCK)
				  WHERE A.[object_id] = C.object_id
						AND A.index_id = C.index_id
						AND C.is_included_column = 0
				  ORDER BY C.key_ordinal ASC
				  FOR XML PATH('')
			  ),
			  1,
			  1,
			  ''
				   ) + ') '
			+ CASE
				  WHEN A.type = 1 THEN
					  ''
				  ELSE
					  COALESCE(
								  'Include ('
								  + STUFF(
									(
										SELECT ',' + QUOTENAME(COL_NAME(A.[object_id], C.column_id))
										FROM sys.index_columns C WITH (NOLOCK)
										WHERE A.[object_id] = C.object_id
											  AND A.index_id = C.index_id
											  AND C.is_included_column = 1
										ORDER BY C.index_column_id ASC
										FOR XML PATH('')
									),
									1,
									1,
									''
										 ) + ') ',
								  ''
							  )
			  END + CASE
						WHEN A.has_filter = 1 THEN
							'Where ' + A.filter_definition
						ELSE
							''
					END + ' With (Drop_Existing = ON, SORT_IN_TEMPDB = ON'
			--when the same index exists you'd better to set the Drop_Existing = ON
			--SORT_IN_TEMPDB = ON is recommended but based on your own environment.
			+ ', Fillfactor = ' + CAST(CASE
										   WHEN fill_factor = 0 THEN
											   100
										   ELSE
											   fill_factor
									   END AS VARCHAR(3)) + CASE
																WHEN A.[is_padded] = 1 THEN
																	', PAD_INDEX = ON'
																ELSE
																	', PAD_INDEX = OFF'
															END + CASE
																	  WHEN D.[no_recompute] = 1 THEN
																		  ', STATISTICS_NORECOMPUTE = ON'
																	  ELSE
																		  ', STATISTICS_NORECOMPUTE = OFF'
																  END + CASE
																			WHEN A.[ignore_dup_key] = 1 THEN
																				', IGNORE_DUP_KEY = ON'
																			ELSE
																				', IGNORE_DUP_KEY = OFF'
																		END + CASE
																				  WHEN A.[allow_row_locks] = 1 THEN
																					  ', ALLOW_ROW_LOCKS = ON'
																				  ELSE
																					  ', ALLOW_ROW_LOCKS = OFF'
																			  END
			+ CASE
				  WHEN A.[allow_page_locks] = 1 THEN
					  ', ALLOW_PAGE_LOCKS = ON'
				  ELSE
					  ', ALLOW_PAGE_LOCKS = OFF'
			  END + CASE
						WHEN P.[data_compression] = 0 THEN
							', DATA_COMPRESSION = NONE'
						WHEN P.[data_compression] = 1 THEN
							', DATA_COMPRESSION = ROW'
						ELSE
							', DATA_COMPRESSION = PAGE'
					END + ') On ' + CASE
										WHEN C.type = 'FG' THEN
											QUOTENAME(C.name)
										ELSE
											QUOTENAME(C.name) + '(' + F.Partition_Column + ')'
									END + ';' --if it uses partition scheme then need partition column
	   AS NVARCHAR(MAX)) AS Index_Create_Statement,
	   C.name AS FileGroupName,
	   'DROP INDEX ' + QUOTENAME(A.[name]) + ' On ' + QUOTENAME(S.name) + '.' + QUOTENAME(OBJECT_NAME(A.[object_id]))
	   + ';' AS Index_Drop_Statement
	FROM sys.indexes A WITH (NOLOCK)
	INNER JOIN sys.objects B WITH (NOLOCK)
		ON A.object_id = B.object_id
	INNER JOIN sys.schemas S
		ON B.schema_id = S.schema_id
	INNER JOIN sys.data_spaces C WITH (NOLOCK)
		ON A.data_space_id = C.data_space_id
	INNER JOIN sys.stats D WITH (NOLOCK)
		ON A.object_id = D.object_id
		   AND A.index_id = D.stats_id
	INNER JOIN
	--The below code is to find out what data compression type was used by the index. If an index is not partitioned, it is easy as only one data compression
	--type can be used. If the index is partitioned, then each partition can be configued to use the different data compression. This is hard to generalize,
	--for simplicity, I just use the data compression type used most for the index partitions for all partitions. You can later rebuild the index partition to
	--the appropriate data compression type you want to use
	(
		SELECT object_id,
			   index_id,
			   data_compression,
			   ROW_NUMBER() OVER (PARTITION BY object_id, index_id ORDER BY COUNT(*) DESC) AS Main_Compression
		FROM sys.partitions WITH (NOLOCK)
		GROUP BY object_id,
				 index_id,
				 data_compression
	) P
		ON A.object_id = P.object_id
		   AND A.index_id = P.index_id
		   AND P.Main_Compression = 1
	OUTER APPLY
	(
	SELECT COL_NAME(A.object_id, E.column_id) AS Partition_Column
	FROM sys.index_columns E WITH (NOLOCK)
	WHERE E.object_id = A.object_id
		  AND E.index_id = A.index_id
		  AND E.partition_ordinal = 1
	) F
	WHERE A.type IN ( 1, 2 ) --clustered and nonclustered
	  AND B.type != 'S'
	  AND OBJECT_NAME(A.[object_id]) NOT LIKE 'queue_messages_%'
	  AND OBJECT_NAME(A.[object_id]) NOT LIKE 'filestream_tombstone_%'
	  AND OBJECT_NAME(A.[object_id]) NOT LIKE 'sys%' --if you have index start with sys then remove it
	  AND B.name = 'AccountReportCurrentDay'

# Find Unused Indexes
	--https://www.sqlshack.com/how-to-identify-and-monitor-unused-indexes-in-sql-server/
    SELECT objects.name AS Table_name,
           indexes.name AS Index_name,
           dm_db_index_usage_stats.user_lookups,
           dm_db_index_usage_stats.user_seeks,
           dm_db_index_usage_stats.user_scans,
           dm_db_index_usage_stats.user_updates,
           'DROP INDEX ' + SCHEMA_NAME(objects.schema_id)+'.'+OBJECT_NAME(objects.object_id) + '.' + indexes.name AS Drop_Index
    FROM sys.dm_db_index_usage_stats
        INNER JOIN sys.objects
            ON dm_db_index_usage_stats.object_id = objects.object_id
        INNER JOIN sys.indexes
            ON indexes.index_id = dm_db_index_usage_stats.index_id
               AND dm_db_index_usage_stats.object_id = indexes.object_id    
    WHERE indexes.is_primary_key = 0 --This line excludes primary key constarint
          AND indexes.is_unique = 0 --This line excludes unique key constarint
          AND dm_db_index_usage_stats.user_updates <> 0 -- This line excludes indexes SQL Server hasn’t done any work with
          AND dm_db_index_usage_stats.user_lookups = 0
          AND dm_db_index_usage_stats.user_seeks = 0
          AND dm_db_index_usage_stats.user_scans = 0
    ORDER BY Index_name DESC;


# Find Invalid Object References

    DECLARE @objname VARCHAR(300)
    
    DECLARE cursor_name CURSOR FAST_FORWARD READ_ONLY FOR
    	SELECT SCHEMA_NAME(schema_id)+'.'+QUOTENAME(name) AS obj
    	FROM sys.objects
    	WHERE type IN ('FN', 'IF', 'TF','V','P') 
    
    OPEN cursor_name
    
    FETCH NEXT FROM cursor_name INTO @objname
    
    WHILE @@FETCH_STATUS = 0
    BEGIN	
    	BEGIN TRY		
    		EXEC sys.sp_refreshsqlmodule @objname	    
    	
    	END TRY
    	BEGIN CATCH
    		PRINT @objname
    		print ERROR_MESSAGE(); 
    		PRINT '---------------------'
    	
    	END CATCH
    
        FETCH NEXT FROM cursor_name INTO @objname
    END
    
    CLOSE cursor_name
    DEALLOCATE cursor_name

# String_Split() with CROSS APPLY and PIVOT

    SELECT pt.EffDt,
           pt.message_source_name,
           pt.execution_path,
           pt.pre_message_time,
           pt.post_message_time,
           pt.elapsed_time_min,
           pt.rows,
           pt.[2],
           pt.[3],
           pt.[4],
           pt.[5],
           pt.[6],
           pt.[7]
    FROM
    (
        SELECT CAST(m.sys_insert_date AS DATE) AS EffDt,
               m.message_source_name,
    		   m.execution_path,
               m.pre_message_time,
               m.post_message_time,
               m.elapsed_time_min,
               m.rows,
               x.value,
               x.rn
        FROM TSource.logging.SSIS_Package_Messages m
             CROSS APPLY
        (
            SELECT ss.value,
                   ROW_NUMBER () OVER (PARTITION BY m.execution_id ORDER BY m.execution_id) AS rn
            FROM STRING_SPLIT(m.execution_path, '\') AS ss
        ) AS x
    ) AS logg
    PIVOT
    (
        MAX(value)
        FOR rn IN ([2], [3], [4], [5], [6], [7])
    ) AS pt
    go

# Another Take on Federal Holidays
    ;WITH yrs AS (
    	SELECT CAST(YEAR(GETDATE()) AS VARCHAR) AS y
    	UNION
    	SELECT CAST(YEAR(GETDATE()) - 1 AS VARCHAR)
    )
    
    ,RefDate AS (
    	SELECT 1 AS mnth,'1/1/' AS datestub 
    	UNION
    	SELECT 2 AS mnth,'2/1/' AS datestub
    	UNION
    	SELECT 5 AS mnth,'5/31/' AS datestub
    	UNION
    	SELECT 6 AS mnth,'6/19/' AS datestub
    	UNION
    	SELECT 7 AS mnth,'7/4/' AS datestub
    	UNION
    	SELECT 9 AS mnth,'9/1/' AS datestub
    	UNION
    	SELECT 10 AS mnth,'10/1/' AS datestub
    	UNION
    	SELECT 11 AS mnth,'11/1/' AS datestub
    	UNION
    	SELECT 12 AS mnth,'12/25/' AS datestub
    					)
    ,dts AS (
    	SELECT RefDate.mnth,
    			CAST(RefDate.datestub + yrs.y AS DATE) AS RefDt,
    			DATEPART(dw, CAST(RefDate.datestub + yrs.y AS DATE)) AS RefDtDOW
    	FROM RefDate
    		CROSS JOIN yrs
    )
    
    SELECT DATEADD(DAY, CASE RefDtDOW WHEN 1 THEN 1 ELSE 0 END, RefDt) AS HolidayDate, 'New Year''s Day' AS Holiday FROM dts WHERE mnth = 1 union
    SELECT DATEADD(DAY, (9-RefDtDOW)+CASE WHEN RefDtDOW IN (1,2) THEN 7 ELSE 14 END  ,RefDt), 'MLK Day' AS Holiday FROM dts  WHERE mnth = 1 UNION   --Martin Luther King, Jr. Day  3rd Monday in January
    SELECT DATEADD(DAY, (9-RefDtDOW)+CASE WHEN RefDtDOW IN (1,2) THEN 7 ELSE 14 END  ,RefDt), 'Presidents'' Day' AS Holiday FROM dts  WHERE mnth = 2 UNION  --Presidents' Day  3rd Monday in February
    SELECT DATEADD(DAY, CASE WHEN RefDtDOW = 1 THEN -6 ELSE 2-RefDtDOW END,RefDt), 'Memorial Day' AS Holiday FROM dts  WHERE mnth = 5 UNION --Memorial Day  Last Monday in May
    SELECT DATEADD(DAY, CASE RefDtDOW WHEN 1 THEN 1 WHEN 7 THEN -1 ELSE 0 END,RefDt), 'Juneteenth' AS Holiday FROM dts  WHERE mnth = 6 AND YEAR(RefDt) >= 2022 UNION  --Juneteenth  6/19 - if Saturday then Friday, if Sunday then Monday
    SELECT DATEADD(DAY, CASE RefDtDOW WHEN 1 THEN 1 ELSE 0 END, RefDt), 'Independence Day' AS Holiday FROM dts  WHERE mnth = 7 UNION --Independence Day  7/4/yyyy (if sunday then monday)
    SELECT DATEADD(DAY, (9-RefDtDOW)+CASE WHEN RefDtDOW IN (1,2) THEN -7 ELSE 0 END  ,RefDt), 'Labor Day' AS Holiday FROM dts  WHERE mnth = 9 UNION  --Labor Day  1st Monday in Sept
    SELECT DATEADD(DAY, (9-RefDtDOW)+CASE WHEN RefDtDOW IN (1,2) THEN 0 ELSE 7 END, RefDt), 'Columbus Day' AS Holiday FROM dts  WHERE mnth = 10 UNION   --Columbus Day 2nd Monday in Oct
    SELECT DATEADD(DAY, CASE DATEPART(dw,DATEADD(d,10,RefDt)) WHEN 1 THEN 1 ELSE 0 END, DATEADD(d,10,RefDt)), 'Veterans'' Day' AS Holiday FROM dts  WHERE mnth = 11 UNION   --Veterans' Day  11/11 (if sunday then monday)
    SELECT DATEADD(DAY, (5-RefDtDOW) + CASE WHEN RefDtDOW <=5 THEN 21 ELSE 28 END, RefDt), 'Thanksgiving Day' AS Holiday FROM dts  WHERE mnth = 11 UNION    --Thanksgiving Day  4th Thursday in November
    SELECT DATEADD(DAY, CASE RefDtDOW WHEN 1 THEN 1 ELSE 0 END, RefDt), 'Christmas Day' AS Holiday FROM dts  WHERE mnth = 12;  --Christmas Day  12/25  (if sunday then monday)


# Create Datatype Definitions for a Table

    SELECT 'cast(null as ' + TYPE_NAME(system_type_id)
           + IIF(TYPE_NAME(system_type_id) = 'varchar',
                 '(' + CAST(max_length AS VARCHAR) + ')',
                 IIF(TYPE_NAME(system_type_id) = 'numeric',
                     '(' + CAST(precision AS VARCHAR) + ',' + CAST(scale AS VARCHAR) + ')',
                     '')) + ') as ' + QUOTENAME(name) + ','
    FROM sys.columns
    WHERE OBJECT_NAME(object_id) = 'Notes';