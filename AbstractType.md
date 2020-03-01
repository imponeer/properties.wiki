##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Properties\AbstractType  







## Methods

| Name | Description |
|------|-------------|
|[__construct](#abstracttype__construct)|Constructor.|
|[get](#abstracttypeget)|Get value without formating|
|[getForDisplay](#abstracttypegetfordisplay)|Return for display|
|[getForEdit](#abstracttypegetforedit)|Return value for editing|
|[getForForm](#abstracttypegetforform)|Get value for form|
|[isDefined](#abstracttypeisdefined)|Is defined (is set)?|
|[isDeprecatedType](#abstracttypeisdeprecatedtype)|Returns if current type is one of deprecated types|
|[reset](#abstracttypereset)|Reset value to default|
|[set](#abstracttypeset)|Set value|
|[setFromRequest](#abstracttypesetfromrequest)|Set var from request|




### AbstractType::__construct  

**Description**

```php
public __construct (object $parent, mixed $defaultValue, bool $required, null|array $otherCfg)
```

Constructor. 

 

**Parameters**

* `(object) $parent`
: Property support implemented class  
* `(mixed) $defaultValue`
: Default value  
* `(bool) $required`
: Is required?  
* `(null|array) $otherCfg`
: Other config data  

**Return Values**

`void`


<hr />


### AbstractType::get  

**Description**

```php
public get (void)
```

Get value without formating 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`mixed`




<hr />


### AbstractType::getForDisplay  

**Description**

```php
public getForDisplay (void)
```

Return for display 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### AbstractType::getForEdit  

**Description**

```php
public getForEdit (void)
```

Return value for editing 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### AbstractType::getForForm  

**Description**

```php
public getForForm (void)
```

Get value for form 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### AbstractType::isDefined  

**Description**

```php
public isDefined (void)
```

Is defined (is set)? 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />


### AbstractType::isDeprecatedType  

**Description**

```php
public isDeprecatedType (void)
```

Returns if current type is one of deprecated types 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />


### AbstractType::reset  

**Description**

```php
public reset (void)
```

Reset value to default 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### AbstractType::set  

**Description**

```php
public set ( $value)
```

Set value 

 

**Parameters**

* `() $value`
:  to set  

**Return Values**

`void`


<hr />


### AbstractType::setFromRequest  

**Description**

```php
public setFromRequest (mixed $key)
```

Set var from request 

 

**Parameters**

* `(mixed) $key`
: Key to read  

**Return Values**

`void`


**Throws Exceptions**


`\PropertyIsLockedException`


`\ValueIsNotInPossibleValuesListException`


<hr />

