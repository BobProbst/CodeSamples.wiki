### Version Management<br\>
http://www.jamesserra.com/archive/2012/09/master-data-services-versioning/<br\>
<br\>
### Useful Slideshow<br\>
http://www.slideshare.net/JeffProm/master-data-services-2016-huntington-beach<br\>
<br\>
###MDSModelDeploy.exe<br\>
[Deploy a Model Deployment Package by Using MDSModelDeploy](https://msdn.microsoft.com/en-us/library/hh479646.aspx)<br\>
[Create a Model Deployment Package by Using MDSModelDeploy](https://msdn.microsoft.com/en-us/library/hh479639.aspx)<br\>
[How to Deploy Master Data Services Models Between Environments](http://www.sqlchick.com/entries/2015/3/16/how-to-deploy-master-data-services-models-between-environments)<br\>
[Video](https://technet.microsoft.com/en-us/library/hh780972.aspx)<br\>
###MAN<br\>
	C:\Program Files\Microsoft SQL Server\120\Master Data Services\Configuration>
		MDSModelDeploy.exe
	MDSModelDeploy <commands> [ <options> ]

	Commands:

	listservices
		Return a list of all service instances.

	listmodels
		Return a list of all models.

	listversions
		Return a list of all versions for the specified model.

	createpackage
		Create an XML package file for the specified model.

	deployclone
		Deploy a clone of a model. All Names and IDs will be identical to the
		model in the package.

	deploynew
		Create a new model by deploying a model package.

	deployupdate
		Update a model version by deploying a model package.

	help
		Display detailed information about a particular command.

	Options:

	Each command has different required or optional valid options.
	Run MDSModelDeploy help <command-name> to see the usage and available
	options for a specific command.

	Examples:

	1. Display the help for the deploynew command

	MDSModelDeploy help deploynew

#Truncate all Members of an Entity
	DECLARE @entity VARCHAR(300) = 'Silverlake_to_Workday_Account_Mapping'
	DECLARE @model VARCHAR(300) = 'Workday'

	DECLARE @sql NVARCHAR(MAX) = N'
		SELECT  *
		FROM    [mdm].'+@model+'_'+@entity +';

		TRUNCATE TABLE [stg].'+@entity +'_Leaf;


		INSERT  INTO [stg].'+@entity +'_Leaf
				( ImportType ,
				  ImportStatus_ID ,
				  BatchTag ,
				  Code
				)
				SELECT  4 AS ImportType ,
						0 AS ImportStatus_ID ,
						''Delete'' AS BatchTag ,
						Code
				FROM    [mdm].'+@model+'_'+@entity +';

		SELECT  *
		FROM    [stg].'+@entity +'_Leaf

		EXEC stg.udp_'+@entity +'_Leaf @VersionName = ''VERSION_1'', @LogFlag = 0, @BatchTag = ''Delete''

		SELECT  *
		FROM    stg.viw_'+@entity+'_MemberErrorDetails
		'

	EXECUTE (@SQL)