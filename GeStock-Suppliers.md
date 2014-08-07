# Suppliers
===========

It's the part of module **[[Gestock|Gestock]]** where you manage suppliers.

## You can : 

* **Create** new Suppliers ; 
* **Edit** a Supplier ; 
* **Delete** a Supplier - you must link the [[Articles|Gestock-Articles]] of this supplier to another suppliers before remove it (@todo [#21](https://github.com/GLSR/glsr/issues/21) | Create Exception);
* Edit the list of [[Articles|Gestock-Articles]] of this supplier.

## Description: 

For each **Suppliers**, you enter 
* _Society name_ ;
* _Address of society_ ;
* _Zip Code_ ; 
* _Town_ ;
* _Phone number standard_ ;
* _Fax number_ ; 
* _Name of contact_ ; 
* _Mobile of contact_ ; 
* _Logistic Family_ - create the different families in the [[Configuration|Configuration]] section ;
* _Dates of Orders_ (choice in the seven day of week); 
* _Delay of Receipt_ (choice between '`A to B`', '`A to C`', '`A to D`', '`A to E`').
    These last choices are to determine automatically the date of order and date of receipt in [[Orders|Gestock-Orders]] action.

Only items from the family of designated supplier will be delivered by it. 