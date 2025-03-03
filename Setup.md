**Set up Company**
* Add VAT-TIN (Tax ID) and EFRIS contact Email in the Company Master.
**Configure E Invoicing Settings**
* Enable Integration.
* Select E Company.
* Enter **URA** Device No
* Set path to Private Key file. Default mode is Sandbox.
* Set the password of the Private Key
* Save and Test connection. Ensure status is Green before proceeding.
* Optional: Set Tax Accounts (**Output VAT** and **Input VAT**) and save.
* **EFRIS** Tax templates will be auto-created with your Tax Accounts - i.e. Sales/Purchases Tax & Charges and Item Tax Templates
**Verify Tax Templates & EFRIS Commodity Codes**
* Confirm newly created item tax templates: Standard Rated (18%), Zero Rated (0%), and Exempt (-)
* Check that you have the EFRIS Commodity Codes you need. New ones can be added manually.
* Check that your EFRIS Commodity Codes have an E Tax Category for one of the item tax templates above.
**EFRIS Currency Codes and EFRIS UOM Codes**
* The app has pre-configured EFRIS Currency Codes for supported ERPNext currencies.
* EFRIS UOM Codes are also pre-configured on the ERPNext UOM table.
* If special or non-standard ERPNext UOMs are used, EFRIS UOM Codes must be set manually.