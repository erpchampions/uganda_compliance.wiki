# Uganda Compliance

Welcome to the Uganda Compliance App Documentation. This guide will help Ugandan Businesses using ERPNext to utilize the app and achieve seamless compliance with local regulatory requirements, starting with the Electronic Fiscal Receipting and Invoicing Solution (EFRIS).

---

## **Introduction**

The **Uganda Compliance App** simplifies VAT compliance for businesses operating in Uganda by integrating ERPNext directly with the **EFRIS**. This app ensures real-time compliance with Uganda Revenue Authority (URA) regulations through automated invoicing, stock management, and seamless data synchronization.

---

## **Highlights**

- Multi-company EFRIS Integration  
- Automatic Tax Template Generation  
- EFRIS Commodity Code Mapping  
- Company & Customer Synchronization with EFRIS  
- Goods & Services Synchronization with EFRIS  
- Multi-Currency & Multi-UOM Support  
- Stock-in / Stock Adjustments  
- E-Invoicing, including Item-level Discounts  
- EFRIS Invoice Synchronization - e.g. Data sources EFD or Portal  
- Payment Mode Support (e.g. Credit, Cash, Cheque, SWIFT Transfer, Mobile Money)  
- POS Awesome Integration  
- EFRIS Sales Invoice / POS Invoice Print Formats  
- Credit Note Management  
- Support for multi-currency transactions (UGX, USD, CNY, EURO, GBP)  
- Request/Response Logging  

---

## **Getting Started with EFRIS**

Follow these quick steps to configure your ERPNext instance with the Uganda Compliance App for EFRIS integration.

### **Prerequisites:**

- Register EFRIS Device and Thumbprint in TEST-Portal. Follow documentation **Step by step guide for EFRIS device and thumbprint registration (TEST).pdf** under **Downloads** section of this page: [https://efristest.ura.go.ug/efrissite/canvas/site_index](https://efristest.ura.go.ug/efrissite/canvas/site_index)  
- Result should be a virtual Device Number and a Private Key file.

---

### **1. Set up Company**

- Add VAT-TIN (Tax ID) and EFRIS contact Email in the Company Master.

---

### **2. Configure E Invoicing Settings:**

- Enable Integration.  
- Select *E Company*.  
- Enter URA *Device No*  
- Set path to Private Key file. Default mode is Sandbox.  
- Set the password of the Private Key  
- Save and Test connection. Ensure status is Green before proceeding.  
- *Optional*: Set Tax Accounts (Output VAT and Input VAT) and save.  
  EFRIS Tax templates will be auto-created with your Tax Accounts - i.e. Sales/Purchases Tax & Charges and Item Tax Templates  

---

### **3. Verify Tax Templates & EFRIS Commodity Codes:**

- Confirm newly created item tax templates: *Standard Rated (18%), Zero Rated (0%), and Exempt (-)*  
- Check that you have the *EFRIS Commodity Codes* you need. New ones can be added manually.  
- Check that your *EFRIS Commodity Codes* have an *E Tax Category* for one of the item tax templates above.

---

### **4. EFRIS Currency Codes and EFRIS UOM Codes**

- The app has pre-configured EFRIS Currency Codes for supported ERPNext currencies.  
- EFRIS UOM Codes are also pre-configured on the ERPNext UOM table.  
- If special or non-standard ERPNext UOMs are used, EFRIS UOM Codes must be set manually.

---

### **5. Choose one or more EFRIS Warehouse(s)**

- Enable the *EFRIS Warehouse* Flag on warehouses that will receive or issue EFRIS stock.  
- Any stock received into transferred this warehouse triggers EFRIS stock-in.  
- EFRIS sales are made from EFRIS warehouses.

---
### **Configuring E Invoicing Settings**

![configuringEInvoiceSettings](https://github.com/user-attachments/assets/397dafbc-8526-48bb-b9c5-571d2a85c220)

### **6. Create Customer, Item, Purchase Item, and Make a Sale!**

- Test your integration with the Sandbox Portal before switching to Live Mode.  
- Create a customer (e.g. "Walkin Customer") and set their EFRIS Customer Type to "B2C"  
- Create an EFRIS item in ERPNext - this auto-creates item in EFRIS  
- Purchase item above into your EFRIS Warehouse - submission auto-creates Stock-in to EFRIS  
- Sale item above from your EFRIS Warehouse - submission of Sales Invoice auto-creates E Invoice in EFRIS  
- EFRIS Sales Invoice can be printed with print format "EFRIS Sales Invoice".

### **How To Create Items**
![single_uom_item](https://github.com/user-attachments/assets/42bcfe32-dc0a-4477-8bf8-1f3c95dca7d4)
### **Stocking In via Purchase Receipt - Local Purchase**
![Purchase_receipting](https://github.com/user-attachments/assets/ac87009f-73df-4229-b229-8a2d2cca98c2)
### **Stocking In using a Stock Transfer from a Purchase Receipt**
![stock_transfer-stockin](https://github.com/user-attachments/assets/03389dfa-b9ac-47ce-be29-79da4d1eb173)
### **Creating a Sales Invoice**
![sales_invoice2](https://github.com/user-attachments/assets/2a25acde-2c03-4bd9-9cc9-e886cc9ef20a)
### **7. Monitor EFRIS Logs**

- View all requests/responses in the E Invoicing Request Log table  

---

## **Key Integrated Services & Features**

### **1. Company Configuration**

- Fetch key EFRIS Company details such as Address and Contact Email from URA with either Tax ID (TIN) or  
  Business Registration Number (BRN).  
- Save these details in ERPNext (via Company Master doctype).  

---

### **2. Sandbox / Live Mode**

- Integrate with EFRIS TEST-Portal or LIVE portals (via new E Invoicing Settings doctype).  
- Support for multiple companies, each with its own EFRIS account.  

---

### **3. Tax Account, Sales/Purchase Tax, and Item Tax Template Configuration**

- Tax Templates are automatically generated during the E Invoicing Setup:  
  - *EFRIS Sales Tax* - Sales Taxes & Charges template. Will be defaulted during sales  
  - *EFRIS Purchase Tax* - Purchase Taxes & Charges template. Will be defaulted during Purchases.  
  - *EFRIS Standard Rated (18%)* - Item Tax Template for Standard-rated goods.  
  - *EFRIS Zero Rated (0%)* - Item Tax Template for Zero-rated goods.  
  - *EFRIS Exempt (-)* - Item Tax Template for Exempt goods.  
- Each item tax template is mapped to specific EFRIS Commodity Codes.  
- During Item Creation, the Item Tax Template is auto-selected based on EFRIS Commodity Code.  
- If a company already has appropriate Tax Templates, they can be manually configured for use.  

---

### **4. Customer Configuration**

- Fetch customer details such as Legal Business Name, Address, and Contact Email from URA using:  
  - Business Registration Number (BRN) for B2B transactions  
  - National Identification Number (NIN) for B2C transactions  
  - Tax ID (TIN) for B2B or B2C transactions  
- Save these details into the Customer Doctype in ERPNext.  

---

### **5. Goods / Item Configuration**

- Create or modify goods/services in ERPNext and sync automatically with EFRIS.  
- Set EFRIS Item, Commodity Code - Item Tax Template is auto-set.  
- Missing EFRIS Commodity Codes can be manually added by the business during the setup.  
- EFRIS Goods/Services are unique to each Company/Seller:  
  - In a multi-company setup, separate ERPNext items must be created for each company.  
- Default item currency is UGX for purchase and sale of goods/services and matches the company currency.  
- The app supports all currencies currently supported by EFRIS, including UGX, USD, CNY, EURO, and GBP.  
- Multiple Units of Measure (UOM) are supported.  
- Configure purchasing or selling in any EFRIS-configured item UOM. Example: Configure an item such as "Sugar" with two UOMs:  
  - "Kilograms (KG)" for procurement  
  - "Packets (PKT)" for sales  
## ** 
---

## **Frequently Asked Questions**

**1. Does the app support EFRIS Offline-Mode?**  
*Answer*: No. Online-Mode only.  

**2. After app installation, I don't have the EFRIS Commodity Codes I need. Where can I get them?**  
*Answer*: Open sheet *Goods_Services_Details v2.xlsx* under the *Downloads* section of this site: [https://efristest.ura.go.ug/efrissite/canvas/site_index](https://efristest.ura.go.ug/efrissite/canvas/site_index)  

**3. After installation, I don't have EFRIS codes on UOM or Currency doctypes.**  
