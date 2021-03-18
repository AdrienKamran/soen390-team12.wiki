**BEGIN: Progress as of 3/17/2021**

# Software Architecture
The models for pretty much every part of the database (in particular, models relating to inventory management) have received significant changes over the course of Sprint 3's development.

To highlight the main ones, individual parts/products have been assigned unique IDs, as opposed to having them be identical and stacked. This was done to allow for defect tracking, as stacks of similar items in the inventory can now be accessed by clicking on the item's row, detailing the IDs of each item and their quality status (either defective or functional). The user has the ability to mark items as defective or functional, as well as the ability to delete items individually (especially useful for items which have been marked as defective).

# User Interface
## Logo
![458b329f24994a945ab4ea42726e96e9](https://user-images.githubusercontent.com/50927558/111558696-a84d0a80-8765-11eb-91e1-31dc40c1db5f.gif)

The Black Diamond ERP system now has its own logo!

## Defect Tracking
![24c67dd5d1c867f93d868fab697df528](https://user-images.githubusercontent.com/50927558/111558807-ddf1f380-8765-11eb-9562-5267a0908b73.gif)

Clicking on a stack of items in the inventory will present the user with a list of those individual items, marked by their unique ID and a quality status indicator. See notes on **Software Architecture** above for further details.

***

## Shipping

![8fb1b42ea6aeeff552108703f2e6c186](https://user-images.githubusercontent.com/50927558/111559379-c6ffd100-8766-11eb-961a-86c5725ebf85.gif)

The shipping/delivery system is a direct extension of the Sales module, prototyped at the end of Sprint 2 and implemented in Sprint 3.

**Shipping**
* After the user makes a sale using the **Sell** tab, the record of the sale is added to the **History** tab and the **Shipping** tab.
* Each sale has its own unique ID, as well as a tracking ID used by the courier.
* Sales enter this tab as "Not Sent", and the status can be updated by the courier. For debug and demonstration purposes, control of the status is in the hands of the user, and can be accessed in the same row as the record.
* The status can be set as either "Not Sent", "In Transit" or "Delivered".

***

## Accounting

![64488531e152b3587a72d6b94bd1df0d](https://user-images.githubusercontent.com/50927558/111559881-bc920700-8767-11eb-82d3-ed77a3983741.gif)

The accounting system is made to keep a record of the profits and expenses accrued by the users. Profits are made by selling products at a markup using a commission rate above 0%. Expenses are the direct result of manufacturing (currently set at 5% of the sum total value of the product's components) and purchasing raw materials.

The first tab displays all the profits (in green) and expenses (in red). The two next tabs are filters, showing the profits and expenses respectively and exclusively.

**END: Progress as of 3/17/2021**