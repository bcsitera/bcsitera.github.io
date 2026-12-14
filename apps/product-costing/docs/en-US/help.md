---
---
# Product Costing | User Guide
The Product Costing solution adds the following functionality to Microsoft Dynamics 365 Business Central:
* Automatic revaluation of the cost of produced items on item ledger entries
* Simulation of product costs based on changes in the unit costs of the materials, resources, work centers or machine centers in the product recipes (BOMs)
* Simulation of the average sales prices of products
* Cost Price Report

## **Table of Contents**
* [Setup](#setup)
* [Automatic Revaluation of Produced Items on Item Ledger Entries](#automatic-revaluation-of-produced-items-on-item-ledger-entries)
  * [Proportional revaluation of item ledger entries](#proportional-revaluation-of-item-ledger-entries)
  * [Detailed revaluation of item ledger entries](#detailed-revaluation-of-item-ledger-entries)
* [Simulation of Product Costs](#simulation-of-product-costs)
  * [Managing simulated material costs](#managing-simulated-material-costs)
  * [Managing simulated resource costs](#managing-simulated-resource-costs)
  * [Managing simulated work center costs](#managing-simulated-work-center-costs)
  * [Managing simulated machine center costs](#managing-simulated-machine-center-costs)
* [Simulation of Product Sales Prices](#simulation-of-product-sales-prices)
* [Cost Price Report](#cost-price-report)

#### Setup
The setup is done on the <**Product Costing Setup**> page in Business Central.
On the <**Revaluation**> FastTab, set up the following fields for the automatic revaluation of item ledger entries:

|**Field**|**Description**|
|-|-|
|Journal Template|The item revaluation journal template (from the item journal templates)|
|Journal Batch|The name of the revaluation journal batch|
|Journal Source Code|The source code|
|Revaluation Amount Dimension|The cost type dimension whose dimension value is added to the revaluation entries of the amounts of the corresponding cost type|
|Remainder Journal Template|The general journal template used to send the remainder that cannot be allocated when revaluing the item ledger entries of produced output to general journal lines|
|Remainder Journal Batch|The name of the general journal batch to which the remainder amount that could not be allocated when revaluing the item ledger entries of products is sent. A separate number series is created for this general journal batch so that these entries can be distinguished.|
|Remainder G/L Account|The G/L account to which the remainder arising during revaluation is posted.|
|Remainder Bal. G/L Account|The balancing G/L account to which the remainder arising during revaluation is posted.|


On the <**Cost Price Report Setup**> FastTab, set up the columns, dimensions, default values etc. shown in the Cost Price Report as follows:



* Dimensions are shown in separate columns of the Cost Price Report if they are set up on the <**Product Costing Setup**> page. The report column shows the dimension values set as default dimensions on the item card of the product. Up to 3 dimension columns can be set up for the report by filling in the following fields:

  1. First Dimension
  2. Second Dimension
  3. Third Dimension



* The Cost Price Report shows the values of the costs included in the products' assembly BOMs grouped into resource groups. The 4 resource groups whose BOM values are to be shown separately in the Cost Price Report must be set up on the <**Product Costing Setup**> page. If a field is left empty, the corresponding column is not shown in the Cost Price Report. The 4 resource groups are set in the following fields:

  1. First Resource Group
  2. Second Resource Group
  3. Third Resource Group
  4. Fourth Resource Group



* If the BC Manufacturing module is used and standard costs are posted through work centers, the Cost Price Report can show the standard costs of products by work center groups in separate columns when these work center groups are set on the <**Product Costing Setup**> page. If these fields are not filled in, the columns are not shown in the report. The 4 work center groups are set in the following fields:

  1. First Work Center Group
  2. Second Work Center Group
  3. Third Work Center Group
  4. Fourth Work Center Group



* The <**Show Item Category**> toggle adds a column to the Cost Price Report that shows the item category set in the <**Item Category**> field on the item cards.



* The <**Show GTIN**> toggle adds a column to the Cost Price Report that shows the numbers set in the <**GTIN**> field on the item card of the product.



* The <**Show Simulated Sales Price**> toggle shows the simulated sales price columns in the Cost Price Report.



* The <**Show Actual Sales Price**> toggle shows the <**Actual Sales Price**> column in the Cost Price Report, which shows the average sales price of the products sold in the selected period.



* In the <**Actual Sales Price Dimension**> field you can select the dimension whose values are used to filter the average sales price shown in the <**Actual Sales Price**> column of the Cost Price Report (customer, region, etc.).



* The <**Packaging Inventory Posting Group**> field defines the inventory posting groups of packaging materials that are shown in the <**Packaging**> column of the Cost Price Report. If this field is left empty in the setup, the packaging values are added to the <**Material**> column.



* The <**Default Period**> field defines which period type is shown by default in the Cost Price Report (Day, Week, Month, Quarter, Year).



* The <**Default No. of Periods**> field defines how many past periods of actual cost are shown in the Cost Price Report.





#### **Automatic Revaluation of Produced Items on Item Ledger Entries**



The costs of products posted at standard cost become actual costs in Business Central when the item ledger entries of the produced items are revalued after the end of the accounting period, once the actual production costs of the period are final. Automatic revaluation of the costs of produced items on item ledger entries can be done in the Item Revaluation Journal (<**Home**> -> <**Revalue Item Ledger Entries**>) in 2 different ways:

&#x09;1. Proportionally

&#x09;2. In detail by cost types

##### 

##### **Proportional revaluation of item ledger entries**



###### **Proportional automatic revaluation of item ledger entries can be done:**

&#x09;1. By quantity (in the base unit of measure of the product)

&#x09;2. By the posted unit cost of the product



###### **Parameters for running the proportional automatic revaluation of item ledger entries:**



|**Field/Toggle**|**Description**|
|-|-|
|Starting Date|The starting date of the date range|
|Ending Date|The ending date of the date range|
|Entry Type|If the BC Assembly solution is used, select <**Assembly Output**> as the entry type; if the Manufacturing module is used, select <**Output**>.|
|Item No.|Item number(s) can be set as a filter if you want to revalue the item ledger entries of specific items only.|
|Inventory Posting Group|Select the inventory posting groups of finished goods, as it is mainly the end product that is revalued.|
|Document No. for Posting|Enter the document number to be used as the document number of the revaluation entry.|
|Total Revaluation Amount|The amount (+/-) to be allocated to the cost of the products produced in the selected date range.|
|Allocation Basis|The options are <**Proportional by Quantity**> or<br /><**Proportional by** (posted) **Cost**>|
|Reason Code|A code carried to the entry that identifies the revaluation and the revaluation period.|
|Revaluation Amount Dimension Value|Optionally, a dimension value can be added to the revaluation entry (it can identify the cost type). This field can also be left empty.|
|Toggle <**Post Automatically**>|If the toggle is off, the system automatically creates the lines with the allocated amounts in the Item Revaluation Journal batch after running, but does not post them. If the toggle is on, the journal batch is posted automatically.|
|Toggle <**Original Entry Doc. No.**>|If the toggle is on, the revaluation entry gets the same document number as the originally posted item ledger entry. In this case the <**Document No. for Posting**> field is not filled in.|



##### 

##### **Detailed revaluation of item ledger entries**

###### 

###### **Parameters for running the detailed revaluation of item ledger entries:**



|**Field/Toggle**|**Description**|
|-|-|
|Starting Date|The starting date of the date range|
|Ending Date|The ending date of the date range|
|Entry Type|If the BC Assembly solution is used, select <**Assembly Output**> as the entry type; if the Manufacturing module is used, select <**Output**>.|
|Item No.|Item number(s) can be set as a filter if you want to revalue the item ledger entries of specific items only.|
|Inventory Posting Group|Select the inventory posting groups of finished goods, as it is mainly the end product that is revalued.|
|Document No. for Posting|Enter the document number to be used as the document number of the revaluation entry.|
|Detailed Cost Allocation Amount|This field shows the amount after the detailed allocation cards have been filled in, to give an overview of the total amount being revalued.|
|Reason Code|A code carried to the entry that identifies the revaluation and the revaluation period.|
|Toggle <**Original Entry Doc. No.**>|If the toggle is on, the revaluation entry gets the same document number as the originally posted item ledger entry. In this case the <**Document No. for Posting**> field is not filled in.|
|Toggle <**Detailed Allocation**>|When the toggle is on, detailed cost allocation can be used for the revaluation.|
|Toggle <**Calculate Proportionally (Base)**>|In detailed cost allocation with proportional revaluation by quantity, the system uses the base unit of measure.|
|Toggle <**Calculate Proportionally by Alternative UoM**>|In detailed cost allocation with proportional revaluation by quantity, the system uses an alternative unit of measure, which is set in the next field, <**Alternative Unit of Measure Code**>.|
|Alternative Unit of Measure Code|The unit of measure code the system uses for proportional revaluation by quantity.|
|Link <**Create New Detailed Allocation**>|Clicking the link opens a page where the parameters of the detailed cost allocation can be set.|



On the <**Detailed Cost Allocation**> page that opens, you can use the <**Detailed Allocation Parameters**> action to prepare cards by cost type for allocating the amounts to the item ledger entries.



###### **Parameters for allocating detailed costs by cost type:**

&#x20;

|**Field/Toggle**|**Description**|
|-|-|
|Revaluation Amount Dimension Value|The dimension value identifying the cost type, which is added to the allocation entry of that cost.|
|Toggle <**Calculate Proportionally (Base)**>|If this toggle is on, the amount of this cost type is allocated to the products proportionally to the quantities in the base unit of measure.|
|Toggle <**Calculate Proportionally by Alternative UoM**>|If this toggle is on, the amount of this cost type is allocated to the products proportionally to the quantities in the alternative unit of measure.|
|Alternative Unit of Measure Code|The alternative unit of measure by which the amounts are allocated to the products. This unit of measure must be set up in the item units of measure table on the item cards of the products, with its relation to the base unit of measure quantity.|
|Reason Code|The reason code appears automatically if it has been set in the parameters for running the revaluation of item ledger entries. A different reason code can also be set in this field.|
|Total Revaluation Amount|The amount of this card's cost type to be allocated to the products.|
|Allocation Basis Dimension 1|Select the dimension by whose values the product quantities on the posted item ledger entries are to be grouped (e.g. DEPARTMENT, ITEM CATEGORY, ITEM ARTICLE etc.)|
|Allocation Basis Dimension 2|Select dimension 2 if the quantities on the posted item ledger entries of the products are to be grouped by two dimensions, i.e. if Allocation Basis Dimension 1 is e.g. DEPARTMENT and Allocation Basis Dimension 2 is ITEM CATEGORY, etc. Leave the field empty if the allocation is done by Allocation Basis Dimension 1 only.|
|Allocation Basis Dimension 1 Value Filter|Select (or exclude) specific dimension values with which the item ledger entries of the products have been posted.|
|Allocation Basis Dimension 2 Value Filter|Select (or exclude) specific dimension values with which the item ledger entries of the products have been posted.|





After filling in the necessary fields, choose <**Next**> to open the next page, where the system has generated lines according to the parameters of the detailed cost allocation card.



###### **Columns of the detailed cost allocation page:**



|**Field**|**Description**|
|-|-|
|Revaluation Amount Dimension Value|Shows the dimension value of the cost type that was set in the parameters of the detailed cost allocation card and whose amounts are allocated according to the allocation basis dimensions.|
|Revaluation Amount|The line amount generated on the line by proportional allocation, entered manually, or calculated from the percentage entered in the <**Revaluation %**> field.|
|Revaluation %|The percentage of the amount assigned to the line created for the allocation basis dimension value. When entered manually, the calculated amount appears in the <**Revaluation Amount**> column; the percentage is filled in automatically if the <**Calculate Proportionally**..> toggle is on in the parameters.|
|Quantity (Base)|The quantity of products produced in the date range set in the parameters, in the base unit of measure, for the line generated by the allocation basis dimension value.|
|Quantity|The quantity of products produced in the date range set in the parameters, in the alternative unit of measure, for the line generated by the allocation basis dimension value.|
|Unit of Measure Code|The alternative unit of measure code, if the parameters specify that costs are allocated by the alternative unit of measure.|
|Allocation Basis Dimension 1|The allocation basis dimension 1 value of the line|
|Allocation Basis Dimension 2|The allocation basis dimension 2 value of the line|
|Reason Code|The reason code of the cost allocation|
|Allocated Costs for Dimension Value|The total amount of the cost type already allocated to the lines|
|Costs to Allocate for Dimension Value|The total amount of the cost type to be allocated to the lines|
|Difference|Shows the amount of the cost type not yet allocated. At the end of the allocation, the amount in this field must be zero.|





###### **Actions on the page:**



|**Action**|**Description**|
|-|-|
|Delete Selected Lines|You can select lines among the generated lines and delete them by choosing <**Delete Selected Lines**>|
|Back|If you need to change the detailed allocation parameters, choose <**Back**>.|
|Finish|When the amounts to be allocated have been allocated to all lines, choose <**Finish**>.|





When allocating the revaluation amounts to the lines, make sure that the <**Difference**> column is zero at the end of the allocation. This means that all amounts have been allocated to the lines. The allocation of the revaluation amounts can also be continued in the <**Detailed Cost Allocation**> table if needed, or if you want to allocate the amounts in Excel.



After choosing <**Finish**>, the data on the page is transferred to the <**Detailed Cost Allocation**> table. To prepare the allocation amounts for the next cost type, fill in the next detailed cost allocation card by choosing <**Cost Allocation Parameters**>.





###### **Entering revaluation amounts or percentages in Excel**

###### 

Revaluation amounts or percentages can also be added to the lines of the <**Detailed Cost Allocation**> table in **Excel**. To do this, prepare the cost type cards by creating the lines needed for cost allocation by cost type on the <**Detailed Cost Allocation**> page. If proportional allocation has not been used, the <**Revaluation Amount**> and <**Revaluation %**> fields on the page are empty.



The lines prepared in the table can be sent to Excel by choosing <**Excel**> -> <**Export to Excel**>. Save the Excel file on your computer and fill in the lines with the required revaluation amounts or percentages. NB! When changing and filling in lines in Excel, fill in either the <**Revaluation Amount**> column or the <**Revaluation %**> column on each line, and leave the other column empty.



In the Excel table you can also change the amount in the <**Costs to Allocate for Dimension Value**> column if it turns out that the total amount to be allocated to this cost type differs from the amount originally sent to Excel. The amount must be changed on all lines related to this cost type, since the amount in the <**Costs to Allocate for Dimension Value**> column is the total amount to be allocated for the whole cost type.



When the revaluation amounts or percentages have been entered in the Excel table, the file can be imported to the <**Detailed Cost Allocation**> page by choosing <**Excel**> -> <**Import from Excel**>.

&#x20;



###### **Posting detailed costs to item ledger entries**



When the cost allocation lines for all cost types have been added to the <**Detailed Cost Allocation**> table, the <**Difference**> column is 0 on all lines and all changes in the table have been made, choose <**Close**>. The page closes and the function parameters page opens, where the <**Detailed Cost Allocation Amount**> field shows the total amount prepared by the detailed allocation to be allocated to the item ledger entries and posted.



To post, choose <**OK**>. The system automatically posts the amounts set in the <**Detailed Cost Allocation**> table by cost type to the item ledger entries, adding the dimension value of the corresponding cost type to the value entries and G/L entries.





#### **Simulation of Product Costs**



To simulate product costs, a separate field <**Simulated Cost Amount**> has been added to the item, resource, work center and machine center cards. In this field you can enter the simulated unit cost, which is used to calculate the simulated standard cost of the product according to the recipe (BOM) on the <**Cost Price Report**> page.



The unit costs entered in the fields on the cards are synchronized with the same information on the following pages:

* <**Manage Material Simulated Cost**>
* <**Manage Resource Simulated Cost**>
* <**Manage Work Center Simulated Cost**>
* <**Manage Machine Center Simulated Cost**>



###### **Managing simulated material costs**



On the <**Manage Material Simulated Cost**> page you can change the simulated cost amounts on item cards in bulk. Simulated unit costs are added to items that have no BOM, as the purpose is to see the effect of changes in component prices on the standard costs of products calculated according to their recipes (BOMs).



**The page has the following columns:**



|**Column**|**Description**|
|-|-|
|No.|Item code|
|Description|Description of the item code|
|Simulated Cost Amount|The simulated unit cost, synchronized with the simulated unit cost in the <**Simulated Cost Amount**> field on the item card.|
|Unit Cost|The average actual unit cost of the item|



On the page you can change the simulated unit cost of the filtered items at once. To do this, choose <**Change Simulated Costs**>. In the <**Change**> field, enter the value by which the unit cost of the item is to be changed. If you want to change the unit cost by a percentage, turn on the <**Percentage**> toggle; the value in the <**Change**> field is then a percentage. The value in the <**Change**> field can be positive or negative.



To reset the simulated cost amount of items to their unit costs, filter the items and choose <**Reset Simulated Costs**>.





###### **Managing simulated resource costs**



On the <**Manage Resource Simulated Cost**> page you can change the simulated cost amounts on resource cards in bulk.



**The page has the following columns:**



|**Column**|**Description**|
|-|-|
|No.|Resource code|
|Name|Name of the resource|
|Resource Group No.|Resource group code|
|Simulated Cost Amount|The simulated unit cost, synchronized with the simulated unit cost in the <**Simulated Cost Amount**> field on the resource card.|
|Unit Cost|The unit cost set on the resource card|



On the page you can change the simulated unit cost of the filtered resources at once. To do this, choose <**Change Simulated Costs**>. In the <**Change**> field, enter the value by which the unit cost of the resource is to be changed. If you want to change the unit cost by a percentage, turn on the <**Percentage**> toggle; the value in the <**Change**> field is then a percentage. The value in the <**Change**> field can be positive or negative.



To reset the simulated cost amount of resources to their unit costs, filter the resources and choose <**Reset Simulated Costs**>.





###### **Managing simulated work center costs**



On the <**Manage Work Center Simulated Cost**> page you can change the simulated cost amounts on work center cards in bulk.



**The page has the following columns:**



|**Column**|**Description**|
|-|-|
|No.|Work center code|
|Name|Name of the work center|
|Work Center Group Code|Work center group code|
|Simulated Cost Amount|The simulated unit cost, synchronized with the simulated unit cost in the <**Simulated Cost Amount**> field on the work center card.|
|Unit Cost|The unit cost set on the work center card|



On the page you can change the simulated unit cost of the filtered work centers at once. To do this, choose <**Change Simulated Costs**>. In the <**Change**> field, enter the value by which the unit cost of the work center is to be changed. If you want to change the unit cost by a percentage, turn on the <**Percentage**> toggle; the value in the <**Change**> field is then a percentage. The value in the <**Change**> field can be positive or negative.



To reset the simulated cost amount of work centers to their unit costs, filter the work centers and choose <**Reset Simulated Costs**>.





###### **Managing simulated machine center costs**



On the <**Manage Machine Center Simulated Cost**> page you can change the simulated cost amounts on machine center cards in bulk.



**The page has the following columns:**



|**Column**|**Description**|
|-|-|
|No.|Machine center code|
|Name|Name of the machine center|
|Simulated Cost Amount|The simulated unit cost, synchronized with the simulated unit cost in the <**Simulated Cost Amount**> field on the machine center card.|
|Unit Cost|The unit cost set on the machine center card|



On the page you can change the simulated unit cost of the filtered machine centers at once. To do this, choose <**Change Simulated Costs**>. In the <**Change**> field, enter the value by which the unit cost of the machine center is to be changed. If you want to change the unit cost by a percentage, turn on the <**Percentage**> toggle; the value in the <**Change**> field is then a percentage. The value in the <**Change**> field can be positive or negative.



To reset the simulated cost amount of machine centers to their unit costs, filter the machine centers and choose <**Reset Simulated Costs**>.





#### **Simulation of Product Sales Prices**



To simulate product sales prices, a separate field <**Simulated Sales Price**> has been added to the item card. In this field you can enter the simulated unit sales price, which is shown in the <**Simul. Sales Price**> column on the <**Cost Price Report**> page. Product sales prices can be simulated in bulk on the <**Manage Simulated Sales Prices**> page.



**The page has the following columns:**



|**Column**|**Description**|
|-|-|
|No.|Item code that has a BOM|
|Description|Description of the item code|
|Simulated Sales Price|The unit sales price of the item resulting from the simulation|
|Actual Sales Price|The average actual unit sales price, calculated from the sales of this item in the range between the <**Period Start**> and <**Period End**> fields.|
|Simul. %|The difference between the simulated unit sales price and the actual sales price, as a percentage|



To simulate the sales price, first calculate the actual sales price on the <**Manage Simulated Sales Prices**> page. To do this, enter the date range of the last reporting period, for which the average actual sales price of the products is calculated, in the <**Period Start**> and <**Period End**> fields.

After setting the date range, choose <**Calculate Actual Sales Price**>.



The simulated sales price can be entered in the field directly, but if you want to simulate the sales price based on the actual sales price, choose <**Change Simulated Sales Prices**>. On the page that opens, you can enter the value by which the actual sales price is to be changed, or turn on the <**Percentage**> toggle if the change is to be a percentage.



To set the simulated sales prices back to the actual sales price, choose <**Reset to Actual Price**>.



The simulated sales prices appear in the Cost Price Report, where the profitability and sales margin of the products are shown based on the simulated sales price.



#### **Cost Price Report**



The <**Status**> field of the Cost Price Report shows whether all values in the report have been calculated.



###### **Cost Price Report options:**



|**Option**|**Description**|
|-|-|
|Period|You can select <**Day**>, <**Week**>, <**Month**>, <**Quarter**> or <**Year**> as the period|
|No. of Periods|The number of periods for which actual costs are shown in the report|
|Custom Period Starting Date|If you want to view a date range different from the Period, enter the starting date in this field.|
|Custom Period Ending Date|If you want to view a date range different from the Period, enter the ending date in this field.|
|Cost Unit of Measure|If you want to view product information in a unit of measure other than the base unit of measure, select that unit of measure in this field. The relation to the base unit of measure must be set up on the item card.|





###### **Cost Price Report filters:**



|**Filter**|**Description**|
|-|-|
|Item No.|Filter by item code (including ranges of item codes)|
|First Dimension|If the <**First Dimension**> field is filled in on the <**Product Costing Setup**> page, <**Cost Price Report Setup**> FastTab, you can filter by the values of this dimension.|
|Second Dimension|If the <**Second Dimension**> field is filled in on the <**Product Costing Setup**> page, <**Cost Price Report Setup**> FastTab, you can filter by the values of this dimension.|
|Third Dimension|If the <**Third Dimension**> field is filled in on the <**Product Costing Setup**> page, <**Cost Price Report Setup**> FastTab, you can filter by the values of this dimension.|
|Base Unit of Measure|If you want the report to show only products with a specific base unit of measure, set that base unit of measure as a filter in this field.|
|Gen. Prod. Posting Group|The general product posting groups of the products shown in the report|
|Inventory Posting Group|The inventory posting groups of the products shown in the report|
|Actual Sales Price Filter|If a dimension for filtering the actual sales revenue is set on the <**Product Costing Setup**> page, <**Cost Price Report Setup**> FastTab, you can filter the data in the <**Actual Sales Price**> column by a value of this dimension.|





* The options and filters of the Cost Price Report can be hidden with the <**Hide Options**> action.
* The actual cost reporting periods of the Cost Price Report can be changed with the <**Previous Period**> and <**Next Period**> actions.
* The periods of the Cost Price Report can be reset by choosing <**Reset Periods**>.
* The filters of the Cost Price Report can be removed with the <**Clear Filters**> action.
* The Cost Price Report can be sent to Excel with the <**Export to Excel**> action.





###### **The Cost Price Report can show the following columns:**



|**Column**|**Description**|
|-|-|
|Base Unit of Measure|The base unit of measure set on the item card of the product|
|Item Category Code|The item category set on the item card of the product|
|First Dimension Value|The default dimension value set on the item card of the product (First Dimension in the Cost Price Report Setup on the <**Product Costing Setup**> page)|
|Second Dimension Value|The default dimension value set on the item card of the product (Second Dimension in the Cost Price Report Setup on the <**Product Costing Setup**> page)|
|Third Dimension Value|The default dimension value set on the item card of the product (Third Dimension in the Cost Price Report Setup on the <**Product Costing Setup**> page)|
|GTIN/EAN|The GTIN/EAN code on the item card|
|No.|The product code on the <**Items**> page|
|Description|The product description|
|Material|The material cost per 1 product unit calculated according to the recipe (BOM) (based on the average actual inventory value)|
|Packaging|The packaging cost per 1 product unit calculated according to the recipe (BOM) (based on the average actual inventory value). If packaging is not set up on the <**Product Costing Setup**> page, <**Cost Price Report Setup**> FastTab, packaging is included in the <**Material**> column of the Cost Price Report.|
|First resource group or first work center group|Appears in the report if the <**First Resource Group**> or <**First Work Center Group**> field is filled in on the <**Product Costing Setup**> page, <**Cost Price Report Setup**> FastTab.|
|Second resource group or second work center group|Appears in the report if the <**Second Resource Group**> or <**Second Work Center Group**> field is filled in on the <**Product Costing Setup**> page, <**Cost Price Report Setup**> FastTab.|
|Third resource group or third work center group|Appears in the report if the <**Third Resource Group**> or <**Third Work Center Group**> field is filled in on the <**Product Costing Setup**> page, <**Cost Price Report Setup**> FastTab.|
|Fourth resource group or fourth work center group|Appears in the report if the <**Fourth Resource Group**> or <**Fourth Work Center Group**> field is filled in on the <**Product Costing Setup**> page, <**Cost Price Report Setup**> FastTab.|
|Total Capacity|Total costs per 1 product unit calculated according to the recipe (BOM), excluding the costs of type <**Item**> in the BOM.|
|Standard Cost|The average standard cost of 1 product unit calculated according to the recipe (BOM)|
|Reporting month (period)|The average actual cost of the product in the reporting month (period). By default, the reporting month (period) is always the month before the current month; it can be changed with the <**Previous Period**> or <**Next Period**> action.|
|Reporting month (period) -1|The average actual cost of the product in the month (period) 1 month (period) before the reporting month (period)|
|Reporting month (period) -2|The average actual cost of the product in the month (period) 2 months (periods) before the reporting month (period)|
|Reporting month (period) -3 (further columns depending on how many periods are set in the report options).|The average actual cost of the product in the month (period) 3 months (periods) before the reporting month (period)|
|Comparison with Previous Period (%)|Comparison of the average actual cost of the product in the reporting month with the average actual cost in the month (period) before the reporting month (period) (as a percentage)|
|Simulated Material Cost|The material cost of the product calculated from the simulated costs of the materials that are its components, based on the quantities set in the product recipe (BOM).|
|Simulated Total Capacity|The total costs of the product calculated from the simulated costs of its component costs (excluding components of type <**Item**>), based on the quantities set in the product recipe (BOM).|
|Simulated Total Cost|The cost of the product calculated from the simulated unit prices of the components, based on the quantities of items and other costs set in the product recipe (BOM).|
|Comparison with Simulated Cost (%)|Comparison of the actual cost of the product unit in the reporting month with the simulated cost, as a percentage|
|Actual Sales Price|The average unit sales price of the product sold in the reporting period selected in the report|
|Actual Gross Profit|Actual sales price - actual cost of the reporting period|
|Actual Sales Margin|Actual gross profit / Actual sales price x 100% (as a percentage)|
|Gross Profit by Simulated Cost|Actual sales price - simulated cost|
|Sales Margin by Simulated Cost|Gross profit by simulated cost / Actual sales price x 100% (as a percentage)|
|Simulated Sales Price|The simulated sales price of the product unit|
|Simulated Sales Price %|The difference from the actual sales price (as a percentage)|
|Simulated Gross Profit (by actual cost)|Simulated sales price - Actual cost in the reporting period|
|Simulated Sales Margin (by actual cost)<br />|Simulated gross profit (by actual cost) / Simulated sales price x 100% (as a percentage)|
|Simulated Sales Gross Profit (by simulated cost)|Simulated sales price - Simulated cost|
|Simulated Sales Margin (by simulated cost)|Simulated sales gross profit (by simulated cost) / Simulated sales price x 100% (as a percentage)|



