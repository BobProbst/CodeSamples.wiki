### Sample Queries

SELECT SI_NAME,si_description, SI_USERGROUPS FROM CI_SYSTEMOBJECTS 
WHERE DESCENDANTS("SI_NAME='USERGROUP-USER'", "SI_NAME='ADMINISTRATORS'")

SELECT SI_NAME,si_description,si_aliases,SI_ENT_USERFULLNAME, SI_USERGROUPS FROM CI_SYSTEMOBJECTS WHERE SI_KIND='USER'

SELECT SI_ID,SI_NAME FROM CI_SYSTEMOBJECTS WHERE SI_KIND='USERGROUP'

Select SI_ID, SI_NAME, si_kind From CI_SYSTEMOBJECTS Where PARENTS("SI_NAME='UserGroup-User'","SI_NAME='bob.probst'")



http://scn.sap.com/docs/DOC-42952

http://www.businessobjectstips.com/category/tips/query-builder/

Login:<br/>
http://sr1bi001:8080/AdminTools/querybuilder/logonform.jsp<br/>
System = SR1BI001:6400