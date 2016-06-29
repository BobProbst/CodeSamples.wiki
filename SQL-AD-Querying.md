# Query Active Directory
http://www.sqlservercentral.com/articles/Active+Directory/138308/

	EXEC master..xp_logininfo @acctname = 'mydomain\lizaguirre',@option = 'all' -- Show all paths a user gets his auth from
	
	EXEC master..xp_logininfo @acctname = 'mydomain\authenticatedusers',@option = 'members'     -- show group members

# Find All AD Groups belonging to an AD Group (using wildcards)
        SELECT  'group' ,
                cn ,
                distinguishedName
        FROM    OPENQUERY(ADSI, 'SELECT CN,distinguishedName 
							FROM ''LDAP://DC=hq,DC=first,DC=int'' 
							WHERE objectCategory=''group'' 
								AND CN=''*_EDM_*'' 
							ORDER BY CN');

# Find all Users belonging to an AD Group
	SELECT  'person' ,
			CN ,
			distinguishedName 
	FROM    OPENQUERY(ADSI, 'SELECT CN,distinguishedName 
				FROM ''LDAP://DC=hq,DC=first,DC=int'' 
				WHERE objectCategory=''person'' 
				   AND objectClass=''user''
				   AND memberOf=''CN=G_EDM_Leadership,OU=EDM,OU=Applications,OU=Infrastructure Management,DC=hq,DC=first,DC=int'' 
				ORDER BY CN');

# Find all groups that a user is a member of
	DECLARE @LdapUsername NVARCHAR(256) = 'rprobst';
	DECLARE @Query NVARCHAR(1024);
	DECLARE @Path NVARCHAR(1024);
    
	SET @Query = '
		SELECT @Path = distinguishedName
		FROM OPENQUERY(ADSI, ''
			SELECT distinguishedName 
			FROM ''''LDAP://DC=hq,DC=first,DC=int''''
			WHERE 
			objectClass = ''''user'''' AND
			sAMAccountName = ''''' + @LdapUsername + '''''
			'')
		';
		
	EXEC sp_executesql @Query, N'@Path NVARCHAR(1024) OUTPUT', @Path = @Path OUTPUT; 
		
	SET @Query = '
		SELECT name 		
		FROM OPENQUERY(ADSI,
		''<LDAP://DC=hq,DC=first,DC=int>;(&(objectClass=group)(objectCategory=group)(member:1.2.840.113556.1.4.1941:=' + @Path + '));name;subtree'')
		order by 1	';

	EXEC sp_executesql @Query; 

# Script for nested AD Trees
	DECLARE @tableau_AD TABLE
		(
		  id INT IDENTITY(1, 1)
				 NOT NULL ,
		  ad_type VARCHAR(20) ,
		  cn VARCHAR(200) ,
		  distinguished_name VARCHAR(200) ,
		  parent_id INT
		);

	DECLARE @id INT;
	DECLARE @name VARCHAR(400);
	DECLARE @sql VARCHAR(MAX);

	--get list of Tableau Groups
	INSERT  INTO @tableau_AD
			( ad_type ,
			  cn ,
			  distinguished_name ,
			  parent_id
			)
			SELECT  'group' ,
					cn ,
					distinguishedName ,
					0
			FROM    OPENQUERY(ADSI, 'SELECT CN,distinguishedName 
								FROM ''LDAP://DC=hq,DC=first,DC=int'' 
								WHERE objectCategory=''group'' 
									AND CN=''G_Tableau_*'' 
								ORDER BY CN');

	--get list of child groups to Tableau
	DECLARE tableau CURSOR
	FOR
		SELECT  id ,
				distinguished_name
		FROM    @tableau_AD
		WHERE   ad_type = 'group'
				AND parent_id = 0;

	OPEN tableau;
	BEGIN TRY

		FETCH NEXT FROM tableau INTO @id, @name;

		WHILE @@FETCH_STATUS = 0
		BEGIN
			SET @sql = 'SELECT ''group'',CN , distinguishedName, ' + CAST(@id AS VARCHAR) + ' 
				FROM OPENQUERY( ADSI, 
				''SELECT CN,distinguishedName 
				FROM ''''LDAP://DC=hq,DC=first,DC=int'''' 
				WHERE objectCategory=''''GROUP'''' 
				   AND memberOf=''''' + @name + ''''' 
				ORDER BY CN'')';

			INSERT  INTO @tableau_AD
					( ad_type ,
					  cn ,
					  distinguished_name ,
					  parent_id
					)
					EXEC ( @sql
						);

			FETCH NEXT FROM tableau INTO @id, @name;
		END;

		CLOSE tableau;
		DEALLOCATE tableau;

	END TRY
	BEGIN CATCH
		CLOSE tableau;
		DEALLOCATE tableau;

	END CATCH;

	--get list of grandchild groups to Tableau
	DECLARE tableau CURSOR
	FOR
		SELECT  id ,
				distinguished_name
		FROM    @tableau_AD
		WHERE   ad_type = 'group'
				AND parent_id <> 0;

	OPEN tableau;
	BEGIN TRY

		FETCH NEXT FROM tableau INTO @id, @name;

		WHILE @@FETCH_STATUS = 0
		BEGIN
			SET @sql = 'SELECT ''group'',CN , distinguishedName, ' + CAST(@id AS VARCHAR) + ' 
				FROM OPENQUERY( ADSI, 
				''SELECT CN,distinguishedName 
				FROM ''''LDAP://DC=hq,DC=first,DC=int'''' 
				WHERE objectCategory=''''GROUP'''' 
				   AND memberOf=''''' + @name + ''''' 
				ORDER BY CN'')';

			INSERT  INTO @tableau_AD
					( ad_type ,
					  cn ,
					  distinguished_name ,
					  parent_id
					)
					EXEC ( @sql
						);

			FETCH NEXT FROM tableau INTO @id, @name;
		END;

		CLOSE tableau;
		DEALLOCATE tableau;

	END TRY
	BEGIN CATCH
		CLOSE tableau;
		DEALLOCATE tableau;

	END CATCH;

	--get list of users for each group
	DECLARE tableau CURSOR
	FOR
		SELECT  id ,
				distinguished_name
		FROM    @tableau_AD
		WHERE   ad_type = 'group';

	OPEN tableau;
	BEGIN TRY

		FETCH NEXT FROM tableau INTO @id, @name;

		WHILE @@FETCH_STATUS = 0
		BEGIN
			SET @sql = 'SELECT ''person'',CN , distinguishedName, ' + CAST(@id AS VARCHAR) + ' 
				FROM OPENQUERY( ADSI, 
				''SELECT CN,distinguishedName 
				FROM ''''LDAP://DC=hq,DC=first,DC=int'''' 
				WHERE objectCategory=''''person'''' 
				   AND objectClass=''''user''''
				   AND memberOf=''''' + @name + ''''' 
				ORDER BY CN'')';

			INSERT  INTO @tableau_AD
					( ad_type ,
					  cn ,
					  distinguished_name ,
					  parent_id
					)
					EXEC ( @sql
						);

			FETCH NEXT FROM tableau INTO @id, @name;
		END;

		CLOSE tableau;
		DEALLOCATE tableau;

	END TRY
	BEGIN CATCH
		CLOSE tableau;
		DEALLOCATE tableau;

	END CATCH;

	--cleanup commas in names
	UPDATE  @tableau_AD
	SET     cn = REPLACE(cn, ',', '');

	--pivot results
	IF OBJECT_ID('tempdb..#TableauList') IS NOT NULL
		DROP TABLE #TableauList;
	WITH    RecursiveCTE
			  AS ( SELECT   cn ,
							id ,
							CAST(cn AS VARCHAR(MAX)) AS TreePath ,
							parent_id
				   FROM     @tableau_AD
				   WHERE    parent_id = 0
				   UNION ALL
				   SELECT   p.cn ,
							p.id ,
							CAST(H.TreePath + ',' + CAST(p.cn AS VARCHAR(100)) AS VARCHAR(MAX)) AS TreePath ,
							p.parent_id
				   FROM     @tableau_AD p
							INNER JOIN RecursiveCTE H ON H.id = p.parent_id
				 )
		SELECT  cn ,
				id ,
				parent_id ,
				TreePath
		INTO    #TableauList
		FROM    RecursiveCTE;
	WITH    CTE
			  AS ( SELECT   id ,
							cn ,
							CONVERT(XML, '<CN><Lvl>' + REPLACE([TreePath], ',', '</Lvl><Lvl>') + '</Lvl></CN>') AS CN_Hierarchy
				   FROM     #TableauList a
				   WHERE    NOT EXISTS ( SELECT 1
										 FROM   #TableauList b
										 WHERE  a.id = b.parent_id )
				 ),
			LevelBreakdown
			  AS ( SELECT   id ,
							cn ,
							CN_Hierarchy.value('(/CN/Lvl)[1]', 'varchar(50)') AS [Level1] ,
							CN_Hierarchy.value('(/CN/Lvl)[2]', 'varchar(50)') AS [Level2] ,
							CN_Hierarchy.value('(/CN/Lvl)[3]', 'varchar(50)') AS [Level3] ,
							CN_Hierarchy.value('(/CN/Lvl)[4]', 'varchar(50)') AS [Level4]
				   FROM     CTE
				 )
		SELECT  Level1 ,
				COALESCE(Level2, Level1) AS Level2 ,
				COALESCE(Level3, Level2, Level1) AS Level3
				,
				cn
		FROM    LevelBreakdown				