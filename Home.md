# [todo]
## data handling
### versionone synch
* import epic data from v1 (filtered by corpInterest = true)
* looks like v1 direct API sucks - so excel import more viable (phpexcel https://phpexcel.codeplex.com/ looks good)
* load epic excel 
* compare and diff with kanban data (https://github.com/benjamine/JsonDiffPatch) 
* let kanban admin decide (slickgrid https://github.com/mleibman/SlickGrid) which diff data to sync
### kanban serverside DAO layer
* use PDO for some more robust data layer
* CRUD stuff for kanban entities

##iteration 2014-03-19
* status / RAG on initiatives 
* especially those crossing the redline (e.g. percentage of delyed items as metric)
* KPI => show actual + target + gap in separate columns
* smaller results 
