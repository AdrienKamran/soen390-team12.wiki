**BEGIN: Progress as of 2/19/2021**

# Software Architecture
## Sales Module (outside of Sprint 2 scope)
![Screenshot 2021-02-16 171019](https://user-images.githubusercontent.com/50927558/108464361-f3026200-724d-11eb-9297-9712396facba.png)
## Inventory Module
![Screenshot 2021-02-16 171224](https://user-images.githubusercontent.com/50927558/108464385-fdbcf700-724d-11eb-9fb0-1528ec8e56fb.png)
## Manufacturing Module (incomplete, see notes)
![Screenshot 2021-02-16 171502](https://user-images.githubusercontent.com/50927558/108464448-280eb480-724e-11eb-9177-98a9915467eb.png)
**NOTES**
One action this module must accomplish is "produce product", which will use raw materials and products from the inventory to produce a product according to a material list.
## Entity Relation Diagram for Raw Materials, Products & Warehouses
![Screenshot 2021-02-16 171331](https://user-images.githubusercontent.com/50927558/108464561-699f5f80-724e-11eb-8279-6c8736b450d3.png)
# User Interface
## Inventory
![cf5372f94c37fab7b610bb64d5e26542](https://user-images.githubusercontent.com/50927558/108464255-c8180e00-724d-11eb-838f-fb920a732d88.gif)

The Inventory is split into 3 tabs: **Inventory, Order, Create**.

**Inventory:**
* Displays the available inventory of raw materials and products in all the warehouses.
* Filtering by warehouse (dropdown on top) is an option.
* Displayed by Name, Type, Quantity, Unit Value (in dollars), and Warehouse where it is stored.
* If two different warehouses carry the same item, there will be two entries in the inventory table, one per warehouse.
* Hovering over a product's name will display (as a tooltip) the materials/products used to create it.

**Order:**
* The user chooses a raw material to order, the warehouse they wish to have it delivered to, the vendor to buy it from, and the desired quantity.
* Once the from fields are filled, the receipt (right side) is filled with the details, and the total cost is calculated.
* Confirming the order by clicking the button will add the materials to the chosen warehouse, and an email will be sent with the invoice to the logged-in user.

**Create:**
* This tab has a dual purpose, to either create a new entry for a raw material OR to edit an existing raw material's data (cascades to all warehouses).
* To create a new raw material, write its name (must not exist already), select "NONE" in the next dropdown, assign a cost, and pick a vendor.
* To edit an existing raw material, leave the name blank, choose an existing material from the dropdown, etc.
* Clicking the "Create / Edit" button will execute the action depending on what was entered in the form.

**END: Progress as of 2/19/2021**

***

**BEGIN: Progress as of 2/20/2021**

## Manufacturing

![03ff640b07f1d7a62ec66ac0c4cfd5ab](https://user-images.githubusercontent.com/50927558/108615602-e14ac700-73d3-11eb-911b-80c2a14ddc5a.gif)

The Inventory is split into 2 tabs: **Material Lists, Production**.

**Material Lists:**
* The user writes the product's name, selects whether the product is a bike or not, then selects the required components and their respective quantities.
* Once the from fields are filled, the user can create the material list by clicking the "Create Material List" button.

**Production:**
* The user chooses a product to produce from a list of all material lists, the warehouse to store it in, and the quantity to produce.
* Once the from fields are filled, a summary of the production request is displayed on the right, including the required components and the current inventory of components. The total value of the product is equal to 105% of the sum of the values of the components.
* Confirming the production by clicking the "Manufacture" button will add the product to the chosen warehouse, and an email will be sent with the manufacturing details to the logged-in user.

***

## Sales

![7dcaabb7181044ce2eaed43717df03d9](https://user-images.githubusercontent.com/50927558/108615604-e871d500-73d3-11eb-9540-3ddb470bd6c8.gif)

The Inventory is split into 2 tabs: **Sell, History**.

**Sell:**
* The user chooses the recipient, the warehouse to source the product from, the product to sell, the quantity to sell, and the commission rate for the sale.
* Once the from fields are filled, the sale invoice is generated on the right, including the total sale price. The total sale price is equal to the product's value multiplied by the commission rate.
* Confirming the sale by clicking the "Sell" button remove the chosen product from the chosen warehouse, and an email will be sent with the sale invoice to the logged-in user. Furthermore, the "History" tab will be updated to include the sale.


**History**
* Displays the history of all sales performed using the ERP software.
* Displayed by ID #, the date of the sale, the product sold, the quantity sold, the warehouse from which the product was sold, the sale total, and the recipient of the product.

**END: Progress as of 2/20/2021**


