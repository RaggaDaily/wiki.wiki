
***

# Excel

## Load, refresh and store spreadsheets with Pivot-Tables and Pivot-Charts

### Using


### Work ahead

Open a new excel workbook and add a database - connection as you like. After that open the database connection in tab "Data"-> "Queries and Connections"-> right click "Properties" -> Uncheck "Enable background refresh". This part was for me important to execute a powershell script which refresh data and actualize the pivot tables and charts.

### Script

I explain you step by step what you have to do.


1. Set excel path to your workbook which you want to use.

`
$filename = 'path/to/excelsourceFile.xlsx'
`

2. 

***