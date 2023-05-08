# Model Basics

## What is a Model?

Every model class represents an object, like a member, a card or an update. Models, most of them represent to an entry in the database (active record). Those classes come with some useful static methods you can use. These are basically functions you can use everywhere you like, e.g. `$member = Member::getById(1)`, which gives you an object with the data of the member with the id 1.

## Database Records

Every model that is a child class of `DbRecordModel` will inherit the following methods:

* Basic methods:
  * create()
  * delete()
  * update()
  * getAll($order_settings, $limit)
  * getByPk($pk)
  * getByUniqueKey($field, $value)
  * getCount($condition)
  * getTableName()
  * getWhere($condition, $order_settings, $limit)
* Advanced methods:
  * setPropValues($array)
  * buildSqlPart($part, $arg_array)

For more details as to how they all work, have a look at the annotations in the `app/models/db_record_model.php` file.

## Usage Examples

**Case 1:**  
Get the number of members that have signed up  
`$member_count = Member::getCount();`

**Case 2:**  
Get the number of members that have activated their accounts (value of status field in database = 'default')  
`$member_count = Member::getCount(['status'=>'default']);`

**Case 3:**  
Get the name of a specific member using their id  
`$member123 = Member::getById(123);`  
`$member_name = $member123->getName();`

**Case 4:**  
Get all levels ordered by their id and echo the name of each  
`$level_array = Level::getAll(['id'=>'DESC']);`  
`foreach($level_array as $level){ echo $level->getName(); }`    

