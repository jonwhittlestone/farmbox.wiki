Setting the selection of products can be done through the admin interface, or by the parsing of a product selection spreadsheet.

## The product selection spreadsheet

The product selection spreadsheet contains the names of products and prices as they appear on an order form. It should include the order code and price.

An example of a product selection form can be downloaded here.

## Product Ingestion

The product selection spreadsheet is saved in the app attached Dropbox in the folder `/new-products`

**Features**

* The spreadsheet takes the same form as the order spreadsheet
* The product name and code are ingested. The product code must be in the format __XXNNNN__
* If a product code exists but the price on the product selection sheet has changed, the price in the database is updated.
* If a product code exists but the name on the product selection sheet has changed, the name in the database is updated.
* Like the order form, the product row must be in the following format:

|                                       | Std Pack size | Insert number of std pack size required \(i\.e\. 3, not weight\) | Current Price \* |
|---------------------------------------|---------------|------------------------------------------------------------------|------------------|
| Village Greens Veg Bag : Large FV3355 | 9\-10 line    | 1                                                                | £30\.00          |

**What columns are ingested?**

Only the first column (Name) and the last (Price) are ingested

**Mini Screencast**

Simply click the *Fetch Products* button as shown below

![product_selection](http://www.howapped.com/assets/files/product_selection.gif)
