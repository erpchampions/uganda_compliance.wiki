# Uganda Compliance

Welcome to the Uganda Compliance App Documentation. This guide will help Ugandan Businesses using ERPNext to utilize the app and achieve seamless compliance with local regulatory requirements, starting with the Electronic Fiscal Receipting and Invoicing Solution (EFRIS).
## [**Modules/Roadmap**](modules)
* EFRIS - VAT Tax Compliance
* Income-Tax - Income Tax compliance (Future)
* CSF-UG - Country-Specific Functionality for Uganda - besides Tax Compliance (Future)

## [**Introduction - EFRIS Module**](introduction)

The Uganda Compliance App connects ERPNext directly to Uganda Revenue Authority's EFRIS system, helping businesses meet mandatory VAT tax requirements without hassle. The app allows users to work directly within ERPNext while keeping the EFRIS portal synchronized or updated.

The EFRIS module of the app includes features needed for full EFRIS compliance for most companies. Basic operations include Goods/Service Configuration, Inventory Management and Invoice/Credit Note Issuing.


---
## [**Highlights - EFRIS Module**](highlights)
* Configure Goods & Services in ERPNext and keep them synchronized with EFRIS

* Manage Inventory - add new stock or adjust stock in ERPNext via local purchase or import (Purchase Request/Stock Entry/Stock Reconciliation)

* Issue & Print compliant invoices with all required EFRIS elements (FDN, QR Code, Antifake Code) using custom print formats for both standard invoices and POS receipts

* Issue Credit notes for returns or adjustments

* Fetch Company or Customer data from EFRIS

* Generate Tax Templates automatically based on URA requirements

* Register the various invoice payment modes used (Credit, Cash, Cheque, SWIFT, Mobile Money)

* Support for multiple currencies - purchase or sell in UGX, USD, CNY, EURO, GBP (as currently supported by EFRIS)

* Support for multiple units of measurement (UOM) when purchasing or selling

* Set up and track multiple EFRIS companies/businesses under one site or ERPNext installation

* Seamlessly work with POS Awesome for retail operations

* 2-Way synchronization between EFRIS and ERPNext allowing users to maintain accurate records across multiple sales channels (EFD devices, online portal, ERPNext)
* Comprehensive request/response logging for troubleshooting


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

**6. [Create Customer](Create-Customer), [Item](Configure-Item), [Purchase Item](Purchase-Item), and Make a Sale! [_more_](Make-a-Sale)**

---

## **Key Integrated EFRIS Services & Features**

[**1. Company Configuration**](Company-Configuration)

* Fetch EFRIS Company details such as Address and Contact Email from URA with either Tax ID (TIN) or
* Business Registration Number (BRN).
* Save these details in ERPNext (via Company Master doctype).

[**2. Sandbox / Live Mode**](Sandbox-Live-Mode)

* Integrate with EFRIS TEST-Portal or LIVE portals (via new E Invoicing Settings doctype).
* Support for multiple companies, each with its own EFRIS account.

[**3. Tax Account, Sales/Purchase Tax, and Item Tax Template Configuration**](configurations)

 * Tax Templates are automatically generated during the E Invoicing Setup:
     * _EFRIS Sales Tax_ - Sales Taxes & Charges template. Will be defaulted during sales
     * _EFRIS Purchase Tax_ - Purchase Taxes & Charges template. Will be defaulted during Purchases.
     * _EFRIS Standard Rated (18%)_ - Item Tax Template for Standard-rated goods.
     * _EFRIS Zero Rated (0%)_ - Item Tax Template for Zero-rated goods.
     * _EFRIS Exempt (-) _- Item Tax Template for Exempt goods.
 * Each item tax template is mapped to specific EFRIS Commodity Codes.
 * During Item Creation, the Item Tax Template is auto-selected based on EFRIS Commodity Code.
 * If a company already has appropriate Tax Templates, they can be manually configured for use.

[**4. Customer Configuration**](Customer-Configuration)

 * Fetch customer details such as Legal Business Name, Address, and Contact Email from URA using:
     * Business Registration Number (BRN) for B2B transactions
     * National Identification Number (NIN) for B2C transactions
     * Tax ID (TIN) for B2B or B2C transactions
 * Save these details into the Customer Doctype in ERPNext.


[**5. Goods / Item Configuration**](Goods-Item-Configuration)

  * Create or modify goods/services in ERPNext and sync automatically with EFRIS.
  * Set EFRIS Item, Commodity Code - Item Tax Template is auto-set.
  * Missing EFRIS Commodity Codes can be manually added by the business during the setup.
  * EFRIS Goods/Services are unique to each Company/Seller:
      * In a multi-company setup, separate ERPNext items must be created for each company.
  * Default item currency is UGX for purchase and sale of goods/services and matches the company currency.
  * The app supports all currencies currently supported by EFRIS, including** UGX, USD, CNY, EURO,** and GBP.
  * Multiple Units of Measure (UOM) are supported.
  * Configure purchasing or selling in any EFRIS-configured item UOM. Example: Configure an item such as "Sugar" with two UOMs:
      * "Kilograms (KG)" for procurement
      * "Packets (PKT)" for sales

---

## [**Frequently Asked Questions**](FAQ)

 **1. Does the app support EFRIS Offline-Mode?** 

_Answer_: No. Online-Mode only. 

 **2. After app installation, I don't have the EFRIS Commodity Codes I need. Where can I get them?**  
_Answer_: Open sheet Goods_Services_Details v2.xlsx under the _Downloads_ section of this site: https://efristest.ura.go.ug/efrissite/canvas/site_index

 **3. After installation, I don't have EFRIS codes on UOM or Currency doctypes.** 
_Answer_: Perform bench migrate on the site and check again





