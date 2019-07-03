[parent](https://github.com/QuiGonJ/DataConversion/wiki/)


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