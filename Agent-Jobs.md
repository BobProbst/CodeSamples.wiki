# Sending Error Emails
	DECLARE @servername varchar(100)
	select @servername = @@SERVERNAME
        
        DECLARE @BR CHAR(2) = CHAR(13)+CHAR(10);
	DECLARE @AgentJobName varchar(200) = 'YourAgentJobNameHere'
        
	DECLARE @EmailRecipients varchar(255) = 'bob.probst@bankatfirst.com'
        
	DECLARE @vcSubject varchar(255) = 'Agent Job Failure:  '+@AgentJobName
        
	DECLARE @vcMessage varchar(max) = 'Job is running on server '+@servername+'.  Please debug and rerun. '
		+@BR+@BR+'Process originally created by Bob Probst.'
        
	EXEC msdb.dbo.sp_send_dbmail
		@profile_name = 'dba',
		@recipients = @EmailRecipients,
		@subject = @vcSubject,
		@Body =@vcMessage,
		@importance = 'High'

# List All Agent Jobs & Steps with Details


	SELECT 
		[sJOB].[name] AS [JobName]
		, [sJSTP].[step_id] AS [JobStepNo]
		, [sJSTP].[step_name] AS [JobStepName]
		, CASE [sJSTP].[subsystem]
			WHEN 'ActiveScripting' THEN 'ActiveX Script'
			WHEN 'CmdExec' THEN 'Operating system (CmdExec)'
			WHEN 'PowerShell' THEN 'PowerShell'
			WHEN 'Distribution' THEN 'Replication Distributor'
			WHEN 'Merge' THEN 'Replication Merge'
			WHEN 'QueueReader' THEN 'Replication Queue Reader'
			WHEN 'Snapshot' THEN 'Replication Snapshot'
			WHEN 'LogReader' THEN 'Replication Transaction-Log Reader'
			WHEN 'ANALYSISCOMMAND' THEN 'SQL Server Analysis Services Command'
			WHEN 'ANALYSISQUERY' THEN 'SQL Server Analysis Services Query'
			WHEN 'SSIS' THEN 'SQL Server Integration Services Package'
			WHEN 'TSQL' THEN 'Transact-SQL script (T-SQL)'
			ELSE sJSTP.subsystem
		  END AS [StepType]    
		, CASE [sJSTP].[on_success_action]
			WHEN 1 THEN 'Quit the job reporting success'
			WHEN 2 THEN 'Quit the job reporting failure'
			WHEN 3 THEN 'Go to the next step'
			WHEN 4 THEN 'Go to Step: ' 
						+ QUOTENAME(CAST([sJSTP].[on_success_step_id] AS VARCHAR(3))) 
						+ ' ' 
						+ [sOSSTP].[step_name]
		  END AS [OnSuccessAction]      
		, CASE [sJSTP].[on_fail_action]
			WHEN 1 THEN 'Quit the job reporting success'
			WHEN 2 THEN 'Quit the job reporting failure'
			WHEN 3 THEN 'Go to the next step'
			WHEN 4 THEN 'Go to Step: ' 
						+ QUOTENAME(CAST([sJSTP].[on_fail_step_id] AS VARCHAR(3))) 
						+ ' ' 
						+ [sOFSTP].[step_name]
		  END AS [OnFailureAction] 
		, [sJSTP].command
		, CASE [sJOB].[enabled]
			WHEN 1 THEN 'Yes'
			WHEN 0 THEN 'No'
		  END AS [IsEnabled]
		, CASE
			WHEN [sSCH].[schedule_uid] IS NULL THEN 'No'
			ELSE 'Yes'
		  END AS [IsScheduled]
		, CASE [sSCH].enabled 
		      WHEN 1 THEN 'Yes'
		      WHEN 0 THEN 'No'
		  END AS [IsScheduleEnabled] 
		, [sJOB].[job_id] AS [JobID]
		, [sDBP].[name] AS [JobOwner]
		, [sCAT].[name] AS [JobCategory]
		, [sJOB].[description] AS [JobDescription]    
		, [sJOB].[date_created] AS [JobCreatedOn]
		, [sJOB].[date_modified] AS [JobLastModifiedOn]
		, [sSVR].[name] AS [OriginatingServerName]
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
		LEFT JOIN [msdb].[dbo].[sysjobsteps] AS [sOSSTP]
			ON [sJSTP].[job_id] = [sOSSTP].[job_id]
			AND [sJSTP].[on_success_step_id] = [sOSSTP].[step_id]
		LEFT JOIN [msdb].[dbo].[sysjobsteps] AS [sOFSTP]
			ON [sJSTP].[job_id] = [sOFSTP].[job_id]
			AND [sJSTP].[on_fail_step_id] = [sOFSTP].[step_id]        
	WHERE [sJOB].[name] IN ('JHA - Dependent Job Control' )     
	ORDER BY [JobName],[JobStepNo]

more great Agent Job scripts here:  http://www.mssqltips.com/sqlservertip/2561/querying-sql-server-agent-job-information/