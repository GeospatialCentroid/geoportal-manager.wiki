With the 'remove staging' (or 'ns') flag set in the django admin,
calling the following will remove all these flagged records from solr
and update their status to 'Needs Review' (or 'nr')
`python manage.py delete -s 'rs'`

--TODO - Add ability to specify which environment to remove a resource from

Other Arguments
-r for reference ids to target for deletion

Passing an "-s 'all'" instead will remove all records from solr
You will be prompted to confirm acceptance before all the records are deleted.

**Note:** From the Resource Management page,
you can also select specific resources to be removed from Staging.
(Production coming soon)

A note on deleting resources from postgres:
As parent and child records are linked, removing a parent causes the system to hang and requires temporarily removing database triggers
To do this the database user requires privileges, giving them SUPERUSER status.
The following script called when logged into the database works for now, though lesser privilege should be considered
```ALTER USER geoportal_admin WITH SUPERUSER;```