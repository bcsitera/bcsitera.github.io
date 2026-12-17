---
---

##### Version 25.0.26351.0 _(available from December 17, 2026)_
- Source Type and Source No. (vendor information) are now posted to G/L entries.
- Improvement related to deferrals.  

##### Version 25.0.26349.0 _(available from December 15, 2026)_
- Added deferral support to Expense Document lines.
- Added the suffix "(CostPocket)" to page names to make them easier to distinguish _(e.g. "Expense Reports (CostPocket)")_.
- HTTP requests for the extension (_Allow HttpClient Requests_) are now allowed automatically.  

##### Version 25.0.26230.0 _(available from August 19, 2026)_
- Added the Due Date and Payment Reference fields to Expense Documents (including the corresponding functionality to populate these fields).
- Added the option to limit the number of documents imported from CostPocket _(the corresponding field must be made visible through personalization in the setup page)_.
- Increased the default timeout for the CostPocket document import function from 100 seconds to 300 seconds.
  - _Required to prevent connection timeouts when importing a large number of documents._  

##### Version 25.0.26125.0 _(available from May 05, 2026)_
- Some non-functional technical improvements in code.
- BC28 compatible version.  

##### Version 24.0.25289.0 _(available from October 17, 2025)_
- Added translations for Latvian, Lithuanian, and Norwegian.
- Fixed an issue where the Country code was left empty on travel reports imported from CostPocket.
- Some non-functional technical improvements.
- BC27 compatible version.  

##### Version 20.0.25062.0 _(available from March 04, 2025)_
- Added events to make possible customer based dimensions logic on expense reports and documents.  

##### Version 20.0.25022.0 _(available from January 22, 2025)_
- Added possibility to choose different number series to expense document _(when relationship with main number series exists)_.
- Fixed issue when manually creating new expense document "Field No. cannot be empty".
- Fixed an issue where changing the Expense report/document number caused related attachments to "disappear" _(the change did not reach the attachments table)_.  

##### Version 20.0.25010.0 _(available from January 10, 2025)_
- Added the ability to specify the VAT Bus. Posting Group value on the expense document.
  - If left unspecified, then value will be taken from the vendor during posting (as before).
- Minor technical improvements to the solution.  

##### Version 20.0.24303.0
- When importing individual expense documents from CostPocket, the control has been switched from date-based to status-based.
  - _If the expense document is successfully imported into BC, a status change request is sent to CostPocket, marking the document's status as 'Submitted'._  

##### Version 20.0.24252.0
- Added payment method automation
  - _On Expense Reports Setup thru action "Payment Method Mapping" it's possible to get Payment Methods from CostPocket (inc. Credit cards) and map them to BC Payment method, so that when card statement is imported from CostPocket, then the payment method is automatically assigned to the expense document._
- Added possibility to choose different number series to expense report _(when relationship with main number series exists)_.  

##### Version 20.0.24144.0
- Fixed issue that prevented importing Expense Reports with daily allowance from CostPocket.  

##### Version 20.0.24134.0
- Improved preview of documents embedded in the solution (including large preview).
  - In addition, you can now choose the format of the attachments received from CostPocket (either PDF or Image).
- Added payment method support for expense documents.  

##### Version 20.0.24107.0
- Added the ability to cancel/correct from the button of the posted expense report and expense documents  

##### Version 20.0.24091.0
- The logic of posting for the expense report has been improved, so that if the Vendor card has a VAT business posting group filled in, it is used in posting.
  - Previously, the “VAT business posting group” was always taken from the “Gen. Business Posting Groups” field “Def. VAT Bus. Posting Group” during posting
- Minor technical additions  

##### Version 20.0.23103.0
- Made the solution compatible with BC22 version
- Added logic when determining the daily allowance account, that dimensions are created for the expense report based on both the employee and the G/L account default dimensions
- Fixed an error situation that occurred when manually creating an expense report (_the system mistakenly went to look for the submitter of the expense report immediately_)
- UX enhancements  

##### Version 15.6.23045.0
- Added fields Country Code (visible) and Country Name (hidden by default) to Expense Report, in order to show country visited on travel report
- Added field Daily allowance entry description (hidden by default) to Expense Report, in order to makedaily allowance G/L entry description editable to user
- Fixed issue, that when changing amounts on expense document lines, then expense document amount on document header did not change immediately (user doesnt have to press F5 anymore)
- Fixed issue, that when expense document had expense type specified but no vendor, then after adding vendor user had to manually remove and reenter cost type in order for the predetermined G/L account to activate  

##### Version 15.6.22178.0
- Fixed situation where it was not possible to add attachments to Expense reports/documents
- Fixed error "The Workflow Event does not exist" that came when reports were imported from CostPocket

##### Version 15.6.22143.1
- It's now possible to add dimensions to expense document lines

##### Version 15.3.22091.0
- Fixed situation where it was possible to post expense report from expense report list without approving although approval workflow was enabled
- Smaller bugfixes and UX improvements

##### Version 15.3.22031.0
- Instead of fixed cost types now there are tree structured editable Expense types that can be synced with CostPocket
- Now You can prepare Expense Report in BC and send it to CostPocket (for adding digitized documents)
- Now You can take pictures of expense documents directly from BC
- Integration between BC and CostPocket now works with status flags - when getting reports and also marking received reports
- Now You can start creation of expense document directly from expense report
- Better prefiltering of G/L account selection
- Travel report fields (Start date and End date and Allowance) now appear only on reports with type Travel
- Fixed situation when adding documents from report didn't make connection between document line and report
- Smaller UX imporvements
