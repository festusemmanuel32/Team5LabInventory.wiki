Welcome to the Team5LabInventory wiki!

adb Class Reference
Inheritance diagram for adb:
 
Public Member Functions
 	adb ()
 
 	log_error ($level, $code, $msg, $mysql_msg="NONE")

 
 	connect ()

 
 	fetch ()

 
 	query ($str_sql)

 
 	get_num_rows ()

 
 	get_insert_id ()

 
Data Fields
 	$str_error

 
 	$error
 
 	$link
 
 	$er_code_prefix
 
 	$result
 
Member Function Documentation
connect	(		)	
creates connection to database
fetch	(		)	
returns a row from a data set
get_insert_id	(		)	
returns last auto generated id
get_num_rows	(		)	
returns number of rows in current dataset
log_error	(	 	$level,
		 	$code,
		 	$msg,
		 	$mysql_msg = "NONE" 
	)		
logs error into database using functions defined in log.php
query	(	 	$str_sql	)	
connect to db and run a query
Field Documentation
$str_error
error description
________________________________________
The documentation for this class was generated from the following file:
•	C:/xampp/htdocs/Team5LabInventory/adb.php

equipment Class Reference
Inheritance diagram for equipment:
 
Public Member Functions
 	add ($id, $name, $price, $supplier, $location, $status)

 
 	view ()

 
 	search ($id)

 
 	update ($id, $name, $price, $supplier, $location, $status)

 
 	delete ($id)

 
  Public Member Functions inherited from adb

Additional Inherited Members
  Data Fields inherited from adb

Detailed Description
Author
: Lydia Kemuma Kinyari description: A class that references the adb class. It contains all the functions and the SQL statements that alter the database code was documented using the zend documentat
Member Function Documentation
add	(	 	$id,
		 	$name,
		 	$price,
		 	$supplier,
		 	$location,
		 	$status 
	)		
The function add the equipment to the database
Parameters
string	$id	this is the unique equipment ID number
string	$name	this is the name of the equipment
double	$price	the price of the equipment
string	$supplier	the supplier of the equipment
string	$location	the current location of the equipment
string	$status	the status of the equipment either available,borrowed or damaged
Returns
object array returns the resilt from running the query
delete	(	 	$id	)	
This function deletes a given the equipment id
Parameters
$id	string $id this is the unique equipment ID number
Returns
object array returns the resilt from running the query
search	(	 	$id	)	
This function searches for a equipment given the equipment id
Parameters
string	$id	this is the unique equipment ID number
Returns
object array returns the resilt from running the query
update	(	 	$id,
		 	$name,
		 	$price,
		 	$supplier,
		 	$location,
		 	$status 
	)		
The function updates the equipment currently in the database the database
Parameters
string	$id	this is the unique equipment ID number
string	$name	this is the name of the equipment
double	$price	the price of the equipment
string	$supplier	the supplier of the equipment
string	$location	the current location of the equipment
string	$status	the status of the equipment either available,borrowed or damaged
Returns
object array returns the resilt from running the query
view	(		)	
This function displays all the equipment in the repsitory
Returns
object array returns the resilt from running the query
________________________________________
The documentation for this class was generated from the following file:
•	C:/xampp/htdocs/Team5LabInventory/equipment.php

equipmentTest Class Reference
Inheritance diagram for equipmentTest:
 
Public Member Functions
 	testAddEquipment ()

 
 	testViewEquipment ()

 
 	testSearchEquipment ()

 
 	testUpdateEquipment ()

 
 	testDeleteInventory ()

 
Detailed Description
Author
Lydia Kinyari
Version
Test class for equipment class
Member Function Documentation
testAddEquipment	(		)	
This method tests the add($id,$name,$price,$supplier,$location,$status) fuction in Equipment class
Parameters
no	parameter
Returns
bool
testDeleteInventory	(		)	
This method tests the delete($id) fuction of the Inventory class
Parameters
no	parameter
Returns
bool
testSearchEquipment	(		)	
This method tests the search($id) function in the Equipment class
Parameters
no	parameter
Returns
bool
testUpdateEquipment	(		)	
This method tests the update($id,$name,$price,$supplier,$location,$status) fuction of the Equipment class
Parameters
no	parameter
Returns
bool
testViewEquipment	(		)	
This method tests the view() function in Equipment class
Parameters
no	parameter
Returns
bool
________________________________________
The documentation for this class was generated from the following file:
•	C:/xampp/htdocs/Team5LabInventory/equipmentTest.php

