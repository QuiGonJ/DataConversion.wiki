Welcome to the DataConversion wiki!

[Cougar-Mountain-Transaction-Export-from-Donor-Perfect-Online(DPO)](https://github.com/QuiGonJ/DataConversion/wiki/Cougar-Mountain-Transaction-Export-from-Donor-Perfect-Online(DPO))



Sales module(SA)
Donor Perfect Online (DPO)
Cougar Mountain (CM)

Export data from DP to CM
==================================

Cougar Mountain Transaction Export from Donor Perfect Online(DPO)

The Import into CM has three parts. One is a Customer list, the second will be transactions, the third will be Administrative Assessments.

**Customer List**
Starting Template: Using File Explorer, Open
     C:\Users\[username]\Dropbox (Bridges)\NCE Moving to Denali Cougar Mountain\Import Templates\AR Customer List.xlsx

(All) Report from Donor Perfect: _Data sheet:_
From DP, reports -> Cougar Mountain - All Donors Setup report. Use the "Donor Perfect Gift Filter", editing the dates within to the ones relevant. Edit so the dates line up from Tuesday to Tuesday.

To prepare the data for import, delete row 1. Rename tab as "Import Data". Create a column between C and D. Label it "Full name". Fill the boxes using this formula: =TRIM(CONCATENATE(B2," ",C2))

Move this page behind Sheet 1 on the import template. Use the fill tool to restore color on line 1.


For each column, use these formulas:
Was: (Go to Sheet1. You will need to fill in each item in yellow.)
A   Customer Number: ='Import Data'!A2
B   AR Code="AR"
C   Customer Type = leave blank
D  Customer Name = ='Import Data'!D2
E   Billing contact Name = =IF('Import Data'!E2<>"",'Import Data'!E2,"")
F   Billing Address Line 1 ='Import Data'!F2
G   Billing Address Line 2 =IF('Import Data'!G2<>"",'Import Data'!G2,"")
H   Billing City = ='Import Data'!H2
I   Billing State / Province = ='Import Data'!I2
J   Billing Postal Code = ='Import Data'!J2
K   Billing Country = United States
...
AI  Date Created = ='Import Data'!L2
AL  EFT Cusomer Flag = 0
AV-BE User Defined Fields = 0
...
BQ   Additional Date  = 'Import Data'!L2

Note the last line of the entries, and then use drag handles to replicate the entries to that line on sheet 1. Starting with column A row 2 on sheet 1, double click the drag handle on the box, and it will fill in all the entries for you.

Create a copy of Sheet1 using CTRL+Mouse Drag and rename the copy as "CM Import."

On page "CM Import", Select All by clicking the top corner box, copy, past Special, Values.

The result will be will be exported to 
-- C:\Users\[username]\Dropbox (Bridges)\NCE Moving to Denali Cougar Mountain\Final Imports\DPO AR Customer imports\AR Customer List 2019-0430.xlsx
-- Note: The date is different every time.

Go to the tab CM Import. Save the one page as 
-- C:\Users\[username]\Dropbox (Bridges)\NCE Moving to Denali Cougar Mountain\Final Imports\DPO AR Customer imports\AR Customer List 2019-0430.txt
-- Notes: You will get a warning that it is saving one tab. This is fine. After saving, close the file without saving again. 

**SA Transactions from DPO to Denali **

Starting Template: Open
-- C:\Users\[username]\Dropbox (Bridges)\NCE Moving to Denali Cougar Mountain\Import Templates\SA Transactions.xlsx

In DPO, open (All) Report from Donor Perfect: _Data sheet:_
From DP, reports -> Cougar Mountain - Transaction Report. Use the "Donor Perfect Gift Filter", editing the dates within to the ones relevant. Edit so the dates line up from Tuesday to Tuesday.

To prepare the data for import, delete row 1. Rename tab as "Import Data". Create a column between C and D. Label it "Full name". Fill the boxes using this formula: =TRIM(CONCATENATE(B2," ",C2))

Convert Column G to numbers, then as change cell format from Currency to Number. We can't have commas in the import. It will break it.

Create a column between H&I. Rename the new column I as "CM Code". 
For items starting xxxx, use  
4010: use =RIGHT(H2,5)
4020: use =RIGHT(H2,5)+2
4030: use =RIGHT(H2,5)+3
4040: use =RIGHT(52,5)+4
5010: use PSFEES

Make sure something exists on each line in column M, pulling from L or N as needed.

Copy page, rename the tabs as Checks and DPO. 
On the Checks tab, delete all transactions that do not read "CK"
On the DPO tab, delete all transactions that read "CK"

Insert 



From DP, reports -> Cougar Mountain - Transaction List will be exported to 
-- C:\Users\DELL\Dropbox (Bridges)\NCE Moving to Denali Cougar Mountain\Final Imports\SA Transactions Apr30.xlsx
-- Note: The date is different every time.



