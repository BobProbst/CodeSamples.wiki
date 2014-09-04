# Sending Error Emails

	DECLARE @EmailRecipients varchar(255) = 'bob.probst@bankatfirst.com'
	DECLARE @vcSubject varchar(255) = 'Agent Job "???" Failed'
	DECLARE @vcMessage varchar(255) = 'Job is running on server ???.  Please debug and rerun. '+
		'Process originally created by Bob Probst.'

	EXEC msdb.dbo.sp_send_dbmail
		@profile_name = 'dbmail',
		@recipients = @EmailRecipients,
		@subject = @vcSubject,
		@Body =@vcMessage