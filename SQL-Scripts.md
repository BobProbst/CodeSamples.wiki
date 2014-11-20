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
		drop_statement = 'drop synonym '+ c.name+'.'+s.name+';',
		create_statement = 'create synonym '+ c.name+'.'+s.name+ ' for '+
					COALESCE(PARSENAME(s.base_object_name,4),@@servername)+'.'+
					COALESCE(PARSENAME(s.base_object_name,3),DB_NAME(DB_ID()))+'.'+
					COALESCE(PARSENAME(s.base_object_name,2),SCHEMA_NAME(SCHEMA_ID()))+'.'+
					PARSENAME(s.base_object_name,1)+';'
	FROM sys.synonyms s
	INNER JOIN sys.schemas c ON s.schema_id=c.schema_id

#List All Agent Jobs, Steps & Commands
	SELECT 
		[sJOB].[job_id] AS [JobID]
		, [sJOB].[name] AS [JobName]
		, [sJSTP].[step_id] AS [JobStepNo]
		, [sJSTP].[step_name] AS [JobStepName]
		, [sJSTP].command
		, [sDBP].[name] AS [JobOwner]
		, [sCAT].[name] AS [JobCategory]
		, [sJOB].[description] AS [JobDescription]
		, CASE [sJOB].[enabled]
			WHEN 1 THEN 'Yes'
			WHEN 0 THEN 'No'
		  END AS [IsEnabled]
		, [sJOB].[date_created] AS [JobCreatedOn]
		, [sJOB].[date_modified] AS [JobLastModifiedOn]
		, [sSVR].[name] AS [OriginatingServerName]
		, CASE
			WHEN [sSCH].[schedule_uid] IS NULL THEN 'No'
			ELSE 'Yes'
		  END AS [IsScheduled]
		, [sSCH].[schedule_uid] AS [JobScheduleID]
		, [sSCH].[name] AS [JobScheduleName]
		, CASE [sJOB].[delete_level]
			WHEN 0 THEN 'Never'
			WHEN 1 THEN 'On Success'
			WHEN 2 THEN 'On Failure'
			WHEN 3 THEN 'On Completion'
		  END AS [JobDeletionCriterion]
	FROM
		[msdb].[dbo].[sysjobs] AS [sJOB]
		LEFT JOIN [msdb].[sys].[servers] AS [sSVR]
			ON [sJOB].[originating_server_id] = [sSVR].[server_id]
		LEFT JOIN [msdb].[dbo].[syscategories] AS [sCAT]
			ON [sJOB].[category_id] = [sCAT].[category_id]
		LEFT JOIN [msdb].[dbo].[sysjobsteps] AS [sJSTP]
			ON [sJOB].[job_id] = [sJSTP].[job_id]
			--AND [sJOB].[start_step_id] = [sJSTP].[step_id]
		LEFT JOIN [msdb].[sys].[database_principals] AS [sDBP]
			ON [sJOB].[owner_sid] = [sDBP].[sid]
		LEFT JOIN [msdb].[dbo].[sysjobschedules] AS [sJOBSCH]
			ON [sJOB].[job_id] = [sJOBSCH].[job_id]
		LEFT JOIN [msdb].[dbo].[sysschedules] AS [sSCH]
			ON [sJOBSCH].[schedule_id] = [sSCH].[schedule_id]
	WHERE [sJOB].[name] IN ('JHA - Dependent Job Control' )     
	ORDER BY [JobName],[JobStepNo]

more great Agent Job scripts here:  http://www.mssqltips.com/sqlservertip/2561/querying-sql-server-agent-job-information/