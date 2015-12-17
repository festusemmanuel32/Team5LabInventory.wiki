
Borrower
                                   Summary

Methods                       Properties                             Constants
search_by_name()       No public properties found                No constants found 
delete_borrower()
addborrower()

No protected methods found No protected properties found N/A
No private methods found No private properties found N/A
Methods

Methods
search_by_name()

search_by_name(\varchar  $borrower_name) : string
Summary. This is the method that searchers using the name of the borrower

Parameters
\varchar	$borrower_name	
This uses the name of the borrower for searching a borrower in the database

Returns

string
addborrower()

addborrower(integer  $borrower_id, \varchar  $borrower_name,   $address, \varchar  $major) : string
Description.This method called addborrower() adds a borrower to the database

Summary.

                     Parameters
integer	$borrower_id	
This is the parameter that takes the id OF THE person to the database

\varchar $borrower_name	
This is the name of the borrower in ths database

$address \varchar	

$major	
This is the major of the borrower.Its

             Returns
string — This method returns a string
delete_borrower()

delete_borrower(\varchar  $borrower_name) : string
Summary. This is the

Description. This is the methid that deletes a borrower from the database as requested.

             Parameters
\varchar  $borrower_name	
This uses the name of the borrower in the parameter.

           Returns
string —
This method returns a string