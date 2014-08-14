# Sending Error Emails

    DECLARE @EmailRecipients varchar(255)
    DECLARE @vcSubject varchar(255)
    DECLARE @vcMessage varchar(255)

    SET @EmailRecipients  = 'GROUP@bankatfirst.com'
    SET @vcSubject = 'JOB Failed'
    SET @vcMessage = 'Please contact IT Support and request assistance.'

    EXEC msdb.dbo.sp_send_dbmail
        @profile_name = 'dbmail',
        @recipients = @EmailRecipients,
        @subject = @vcSubject,
        @Body =@vcMessage