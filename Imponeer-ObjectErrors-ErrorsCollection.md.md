Imponeer\ObjectErrors\ErrorsCollection
===============

Collection of errors




* Class name: ErrorsCollection
* Namespace: Imponeer\ObjectErrors
* This class implements: ArrayAccess, Countable, Serializable, JsonSerializable


Constants
----------


### MODE_1_PARAM

    const MODE_1_PARAM = 0





### MODE_2_PARAMS

    const MODE_2_PARAMS = 1





### MODE_2_AS_PREFIX

    const MODE_2_AS_PREFIX = 2





Properties
----------


### $mode

    public integer $mode = self::MODE_1_PARAM

Mode how this errors collection works



* Visibility: **public**


### $errors

    private array $errors = array()

Errors data



* Visibility: **private**


Methods
-------


### __construct

    mixed Imponeer\ObjectErrors\ErrorsCollection::__construct(integer $mode)

ErrorsCollection constructor.



* Visibility: **public**


#### Arguments
* $mode **integer**



### offsetExists

    boolean Imponeer\ObjectErrors\ErrorsCollection::offsetExists(mixed $offset)

Checks if offset exists



* Visibility: **public**


#### Arguments
* $offset **mixed**



### offsetGet

    mixed Imponeer\ObjectErrors\ErrorsCollection::offsetGet(mixed $offset)

Gets by pos



* Visibility: **public**


#### Arguments
* $offset **mixed**



### offsetSet

    mixed Imponeer\ObjectErrors\ErrorsCollection::offsetSet(mixed $offset, mixed $value)

Sets by pos



* Visibility: **public**


#### Arguments
* $offset **mixed**
* $value **mixed**



### offsetUnset

    mixed Imponeer\ObjectErrors\ErrorsCollection::offsetUnset(mixed $offset)

Tries to unset by offset but instead returns error



* Visibility: **public**


#### Arguments
* $offset **mixed**



### isEmpty

    boolean Imponeer\ObjectErrors\ErrorsCollection::isEmpty()

Is empty?



* Visibility: **public**




### clear

    mixed Imponeer\ObjectErrors\ErrorsCollection::clear()

Clear errors list



* Visibility: **public**




### getHtml

    string Imponeer\ObjectErrors\ErrorsCollection::getHtml()

Gets errors list as HTML



* Visibility: **public**




### __toString

    string Imponeer\ObjectErrors\ErrorsCollection::__toString()

Converts errors list to string



* Visibility: **public**




### add

    mixed Imponeer\ObjectErrors\ErrorsCollection::add(array $err_data)

Adds an



* Visibility: **public**


#### Arguments
* $err_data **array**



### count

    mixed Imponeer\ObjectErrors\ErrorsCollection::count()





* Visibility: **public**




### serialize

    mixed Imponeer\ObjectErrors\ErrorsCollection::serialize()





* Visibility: **public**




### unserialize

    mixed Imponeer\ObjectErrors\ErrorsCollection::unserialize($serialized)





* Visibility: **public**


#### Arguments
* $serialized **mixed**



### jsonSerialize

    mixed Imponeer\ObjectErrors\ErrorsCollection::jsonSerialize()





* Visibility: **public**




### toArray

    array Imponeer\ObjectErrors\ErrorsCollection::toArray()

Export data to array



* Visibility: **public**




### toJson

    string Imponeer\ObjectErrors\ErrorsCollection::toJson()

Export data to json



* Visibility: **public**



