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


