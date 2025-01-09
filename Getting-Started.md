Follow these quick steps to configure your ERPNext instance with the Uganda Compliance App for EFRIS integration.

**Prerequisites:**

* Register EFRIS Device and Thumbprint in TEST-Portal. Follow documentation *Step by step guide for EFRIS device and thumbprint registration (TEST).pdf* under *Downloads* section of this page: [https://efristest.ura.go.ug/efrissite/canvas/site_index](https://efristest.ura.go.ug/efrissite/canvas/site_index)
* Result should be a virtual Device Number and a Private Key file.

**1. Set up Company**
    
* Add VAT-TIN (Tax ID) and EFRIS contact Email in the Company Master.

**2. Configure E Invoicing Settings:**

* Enable Integration.

* Select *E Company*.
    
* Enter URA *Device No*

* Set path to Private Key file. Default mode is Sandbox.

* Set the password of the Private Key

* Save and Test connection. Ensure status is Green before proceeding.
   
* *Optional*: Set Tax Accounts (Output VAT and Input VAT) and save. 
EFRIS Tax templates will be auto-created with your Tax Accounts - i.e. Sales/Purchases Tax & Charges and Item Tax Templates


**3. Verify Tax Templates & EFRIS Commodity Codes:**

* Confirm newly created item tax templates: *Standard Rated (18%), Zero Rated (0%), and Exempt (-)*

* Check that you have the *EFRIS Commodity Codes* you need. New ones can be added manually.
    
* Check that your *EFRIS Commodity Codes* have an *E Tax Category* for one of the item tax templates above.


**4. EFRIS Currency Codes and EFRIS UOM Codes**

* The app has pre-configured EFRIS Currency Codes for supported ERPNext currencies.
    
* EFRIS UOM Codes are also pre-configured on the ERPNext UOM table.
    
* If special or non-standard ERPNext UOMs are used, EFRIS UOM Codes must be set be manually.

**5. Choose one or more EFRIS Warehouse(s)**

* Enable the *EFRIS Warehouse* Flag on warehouses that will receive or issue EFRIS stock.
* Any stock received into transferred this warehouse triggers EFRIS stock-in.
* EFRIS sales are made from EFRIS warehouses

**5. Create Customer, Item, Purchase Item, and Make a Sale!**

*  Test your integration with the Sandbox Portal before switching to Live Mode.
*  Create a customer (e.g. "Walkin Customer") and set their EFRIS Customer Type to "B2C"
*  Create an EFRIS item in ERPNext - this auto-creates item in EFRIS
*  Purchase item above into your EFRIS Warehouse - submission auto-creates Stock-in to EFRIS
*  Sale item above from your EFRIS Warehouse - submission of Sales Invoice auto-creates E Invoice in EFRIS
*  EFRIS Sales Invoice can be printed with print format "EFRIS Sales Invoice".

**6. Monitor EFRIS Logs:**

* View all requests/responses in the E Invoicing Request Log table
