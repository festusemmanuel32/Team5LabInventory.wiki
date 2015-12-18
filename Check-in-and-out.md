
Version

2.2 

Parameters


declares $equip_id,$stud_id,$status & $date and $equip_location as variables of Checks class  


Checks Class Reference adb      
 

Inheritance diagram for Checks:


  


 Public Member Functions 

  checkOut ($equip_id, $stud_id, $status, $date, $equip_loaction) 
  
  checkIn ($equip_id, $stud_id, $equip_loaction, $date) 
  

Member Function Documentation
 


checkIn  (   $equip_id,  
    $stud_id,  
    $equip_loaction,  
    $date  
 )   


boolean checkIn($equip_id,$stud_id,$equip_location,$date) allows users to check in equipment given their the equipment id and loaction 

Parameters


integer $equip_id,// The assigned id for an equipment  
integer $stud_id,// The assigned id for a student  
varchar $equip_location,// The assigned location of an equipment  
date $date,// The date for checking out the equipment  
 $str_query// this ia a variable that holds the query. It inserts into the database the information on the equipment if any  

Returns

$this->fetch()//this returns the value of the query if there is any in the database. 
 


checkOut  (   $equip_id,  
    $stud_id,  
    $status,  
    $date,  
    $equip_loaction  
 )   


boolean checkOut($equip_id,$stud_id,$equip_location,$status,$date) allows users to check out equipment given their the equipment id and loaction 

Parameters


integer $equip_id,// The assigned id for an equipment  
integer $stud_id,// The assigned id for a student  
varchar $equip_location,// The assigned location of an equipment  
char $status,// The currnet status of the equipment  
date $date,// The date for checking out the equipment  
 $str_query// this ia a variable that holds the query. It updates the database to get the information on the equipment if any  

Returns

$this->fetch()//this returns the value of the query if there is any in the database. 

The documentation for this class was generated from the following file:•C:/Users/Jacque/Downloads/se/checks.php
