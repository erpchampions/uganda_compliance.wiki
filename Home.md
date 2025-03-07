# Uganda Compliance

Welcome to the Uganda Compliance App Documentation. This guide will help Ugandan Businesses using **ERPNext** to utilize the app and achieve seamless compliance with local regulatory requirements, starting with the Electronic Fiscal Receipting and Invoicing Solution (**EFRIS**).

## [**Introduction**](introduction)

The Uganda Compliance App simplifies VAT compliance for businesses operating in Uganda by integrating **ERPNext** directly with the **EFRIS**. This app ensures real-time compliance with Uganda Revenue Authority (**URA**) regulations through automated invoicing, stock management, and seamless data synchronization.

---
## [**Highlights**](highlights)
* Multi-company EFRIS Integration
* Automatic Tax Template Generation
* EFRIS Commodity Code Mapping
* Company & Customer Synchronization with EFRIS
* Goods & Services Synchronization with EFRIS
* Multi-Currency & Multi-UOM Support
* Stock-in / Stock Adjustments
* E-Invoicing, including Item-level Discounts
* EFRIS Invoice Synchronization - e.g. Data sources **EFD** or Portal
* Payment Mode Support (e.g. Credit, Cash, Cheque, SWIFT Transfer, Mobile Money)
* POS Awesome Integration
* EFRIS Sales Invoice / POS Invoice Print Formats
* Credit Note Management
* Support for multi-currency transactions (UGX, USD, CNY, EURO, GBP)
* Request/Response Logging


---

## [**Getting Started with EFRIS**](Getting-Started-with-EFRIS)

Follow these quick steps to configure your ERPNext instance with the Uganda Compliance App for EFRIS integration.

**Prerequisites:**

 * Register EFRIS Device and Thumbprint in TEST-Portal. Follow documentation Step by step guide for EFRIS device and thumbprint registration (TEST).pdf under Downloads section of this page: https://efristest.ura.go.ug/efrissite/canvas/site_index
 * Result should be a virtual Device Number and a Private Key file.


[**1. Set up Company**](Set-up-Company)
* Add VAT-TIN (Tax ID) and EFRIS contact Email in the Company Master.

[**2. Configure E Invoicing Settings:**](Configure-E-Invoicing-Settings)

 * Enable Integration.
* Select E Company.
* Enter URA Device No
* Set path to Private Key file. Default mode is Sandbox.
* Set the password of the Private Key
* Save and Test connection. Ensure status is Green before proceeding.
* _Optional:_ Set Tax Accounts (Output VAT and Input VAT) and save.
* EFRIS Tax templates will be auto-created with your Tax Accounts - i.e. Sales/Purchases Tax & Charges and Item Tax Templates


[**3. Verify Tax Templates & EFRIS Commodity Codes:**](Verify-Tax-Templates-EFRIS-Commodity-Codes)

* Confirm newly created item tax templates: Standard Rated (18%), Zero Rated (0%), and Exempt (-)
* Check that you have the EFRIS Commodity Codes you need. New ones can be added manually.
* Check that your EFRIS Commodity Codes have an E Tax Category for one of the item tax templates above.


[**4. EFRIS Currency Codes and EFRIS UOM Codes**](EFRIS-Currency-Codes-and-EFRIS-UOM-Codes)

    * Enable the EFRIS Warehouse Flag on warehouses that will receive or issue EFRIS stock.
    * Any stock received into transferred this warehouse triggers EFRIS stock-in.
    * EFRIS sales are made from EFRIS warehouses.


**5. Choose one or more EFRIS Warehouse(s)**

**6. Create Customer, Item, Purchase Item, and Make a Sale!**

---

## **Key Integrated Services & Features**

[**1. Company Configuration**](Company-Configuration)

[**2. Sandbox / Live Mode**](Sandbox-Live-Mode)

[**3. Tax Account, Sales/Purchase Tax, and Item Tax Template Configuration**](configurations)

[**4. Customer Configuration**](Customer-Configuration)

[**5. Goods / Item Configuration**](Goods-Item-Configuration)

---

## [**Frequently Asked Questions**](FAQ)

 **1. Does the app support EFRIS Offline-Mode?**  

 **2. After app installation, I don't have the EFRIS Commodity Codes I need. Where can I get them?**  

 **3. After installation, I don't have EFRIS codes on UOM or Currency doctypes.** 





