
-----

**A more extensive and official version of this article is on its way, stay tuned!**

-----

Your project is running for a while, and like every system, there is temporary data accumulating and clogging up the database or the media folder. 

Here are some steps and guidelines on how to keep your system clean

## Regular cleanup and maintenance

First and foremost:
**Always take care to remove any temporary items as soon as you are done using them.**

If that's not possible / feasable, at least make sure you have regular maintenance / cleanup jobs implemented and scheduled for your project!
(Check [Creating Strategy to Process Instances][maintenance] for more info on how to do so)


Also make sure to configure maximum amount of saved values as low as possible, check [SavedValues Cleanup][saved] for more details.

And last, but not least, configure the `cleanUpLogsJobPerformable` to regularly delete cronjob log files, as described [here][logs] under the headline "CronJob Logs Clean-up"

[saved]: https://help.hybris.com/1811/hcd/076cde47206048b9ada3fa0d336c1060.html
[maintenance]: https://help.hybris.com/1811/hcd/8b9ba2218669101483e7f2ca38a2de96.html
[logs]: https://help.hybris.com/1811/hcd/8b9ce4868669101499b2f0f25ef9395f.html

## One-time Cleanup Procedure

The cleanup is done via generated impex scripts so it happens correctly via the hybris persistence.

You could also write a groovy script, but then you would have to implement your own multi-threading to speed up the deletion, which impex provides out-of-the-box.

> The impex script below is just a baseline, feel free to add additional types and/or modify the queries to
> select the items that need to be deleted as necessary for your project!
>
> Common candidates are:
>
> - old Carts
> - old Orders (if order fulfillment happens in another system)
> - deactivated user accounts
> - discontinued products (including all related data like images)
> - unused WCMS content
> - ...

1. Export the items to remove. Go to hac: Console -> ImpEx Export
    ```impex
    # Assumption: you don't have any Impex jobs that you explicitly configure / schedule
    # -> you can delete everything related to impex
    REMOVE ImpexMedia;pk[unique=true]
    "#% impex.exportItemsFlexibleSearch(""select {pk} from {ImpexMedia!}"");"
    
    REMOVE ImpExExportMedia;pk[unique=true]
    "#% impex.exportItemsFlexibleSearch(""select {pk} from {ImpExExportMedia!}"");"
    
    REMOVE ImpExImportCronJob;pk[unique=true]
    "#% impex.exportItemsFlexibleSearch(""select {pk} from {ImpExImportCronJob!}"");"
    
    REMOVE ImpExExportCronJob;pk[unique=true]
    "#% impex.exportItemsFlexibleSearch(""select {pk} from {ImpExExportCronJob!}"");"
    
    # unscheduled catalog syncs, with an auto-generated code
    REMOVE CatalogVersionSyncCronJob;pk[unique=true];;
    "#% impex.exportItemsFlexibleSearch(""select {pk} from {CatalogVersionSyncCronJob! as cj left join trigger as t on {t:cronJob} = {cj:pk} } where {cj:code} like '0000____' and {t:pk} is null"");"

    # solr index cronjobs
    REMOVE SolrIndexerCronJob;pk[unique=true]
    "#% impex.exportItemsFlexibleSearch(""select {cj:pk} from {SolrIndexerCronJob! as cj left join trigger as t on {t:cronJob} = {cj:pk} } where {cj:code} like '0000____' and {t:pk} is null"");"

    # solr hot update jobs
    REMOVE SolrIndexerHotUpdateCronJob;pk[unique=true]
    "#% impex.exportItemsFlexibleSearch(""select {pk} from {SolrIndexerHotUpdateCronJob!}"");"

    # solr index jobs
    REMOVE ServicelayerJob;pk[unique=true]
    "#% impex.exportItemsFlexibleSearch(""select {pk},{code} from {ServicelayerJob! as j left join trigger as t on {t:job} = {j:pk} } where ( {j:code} like 'solrIndexerJob_full_%' or {j:code} like 'solrIndexerJob_update_%') and {t:pk} is null"");"

    # left-over job logs
    REMOVE JobLog; pk[unique=true]
    "#% impex.exportItemsFlexibleSearch(""select {pk} from {JobLog} where {cronjob} is null"");"
    ```
1. Use the generated zip file to delete all items

    1. Open Backoffice, System -> Tools -> Import
    1. "Upload" zip file from step 1, "Create"
    1. Select `importscript.impex` as "Import file in ZIP"
    1. "Next"
    1. make sure that "Allow code execution from within the file" is checked
    1. "Start"
    
   You can ignore any errors when importing/deleting the data
  
1. Go to hac, Maintenance -> Cleanup -> Delete Orphaned Media\
   It takes a while for the list of orphaned files to load, be patient...

## Cleanup saved values and `props` table

Saved Values = item modification history displayed in the admin tab of the backoffice.

It is recommend to keep as little history as possible, because you will accumulate a lot of garbage in your database otherwise.

```properties
# Specifies the number of entries displayed in the "Last Changes" field on the "Administration" tab
# in the hybris Management Console. The very last change (if available) is always displayed,
# even if this property is set to 0 (zero).

hmc.storing.modifiedvalues.size=0
```

Deleting those items with impex as shown above is not feasible, because there are usually millions of entries to delete.


execute this script in the hac scripting console(**make sure you enable commit mode!**)
```groovy
jdbcTemplate.update("TRUNCATE TABLE savedvalues")
jdbcTemplate.update("TRUNCATE TABLE savedvalueentry")
jdbcTemplate.update("""
DELETE FROM props WHERE itemtypepk IN ( 
    SELECT pk FROM composedtypes 
    WHERE internalcode = 'SavedValues' 
    OR internalcode = 'SavedValueEntry' 
)
""")
```

Since this operates directly on the database, make sure to clear all caches / restart the server, or even better, execute the SQL statements during a system downtime directly on the database!
