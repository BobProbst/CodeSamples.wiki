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
		@profile_name = 'dbmail',
		@recipients = @EmailRecipients,
		@subject = @vcSubject,
		@Body =@vcMessage,
		@importance = 'High'