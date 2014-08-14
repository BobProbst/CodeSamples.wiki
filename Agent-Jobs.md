# Sending Error Emails

	DECLARE @EmailRecipients varchar(255) = 'bob.probst@bankatfirst.com'
	DECLARE @vcSubject varchar(255) = 'JOB Failed'
	DECLARE @vcMessage varchar(255) = 'Please contact IT Support and request assistance.'

	EXEC msdb.dbo.sp_send_dbmail
		@profile_name = 'dbmail',
		@recipients = @EmailRecipients,
		@subject = @vcSubject,
		@Body =@vcMessage