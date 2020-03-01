##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Properties\PropertiesSupport  

Contains methods for dealing with object properties





## Methods

| Name | Description |
|------|-------------|
|[__get](#propertiessupport__get)|Magic function to get property value by accessing it by name|
|[__isset](#propertiessupport__isset)|Checks if var exists|
|[__set](#propertiessupport__set)|Magic function to work with properties as class variables (set them)|
|[assignVar](#propertiessupportassignvar)|assign a value to a variable|
|[assignVars](#propertiessupportassignvars)|Assigns values from array to vars|
|[cleanVars](#propertiessupportcleanvars)|Returns cleaned vars array|
|[doSetFieldAsRequired](#propertiessupportdosetfieldasrequired)|Sets field as required|
|[getChangedVars](#propertiessupportgetchangedvars)|Gets changes vars|
|[getDefaultVars](#propertiessupportgetdefaultvars)|Gets default values for all vars|
|[getProblematicVars](#propertiessupportgetproblematicvars)|Gets an array with required but not specified vars|
|[getValues](#propertiessupportgetvalues)|Returns the values of the specified variables|
|[getVar](#propertiessupportgetvar)|Returns a specific variable for the object in a proper format|
|[getVarForDisplay](#propertiessupportgetvarfordisplay)|Gets var value for displaying|
|[getVarForEdit](#propertiessupportgetvarforedit)|Gets var value for editing|
|[getVarForForm](#propertiessupportgetvarforform)|Gets var value for form|
|[getVarInfo](#propertiessupportgetvarinfo)|Returns array of vars or only one var (if name specified) with selected info field|
|[getVarNames](#propertiessupportgetvarnames)|Return array of properties names|
|[getVars](#propertiessupportgetvars)|returns all variables for the object|
|[initCommonVar](#propertiessupportinitcommonvar)|Inits common var|
|[isChanged](#propertiessupportischanged)|If is object variables has been changed?|
|[setVar](#propertiessupportsetvar)|Sets var value|
|[setVarInfo](#propertiessupportsetvarinfo)|Sets var info|
|[setVars](#propertiessupportsetvars)|Assign values to multiple variables in a batch|
|[toArray](#propertiessupporttoarray)|Returns properties as key-value array|




### PropertiesSupport::__get  

**Description**

```php
public __get (string $name)
```

Magic function to get property value by accessing it by name 

 

**Parameters**

* `(string) $name`

**Return Values**

`mixed`




<hr />


### PropertiesSupport::__isset  

**Description**

```php
public __isset (string $name)
```

Checks if var exists 

 

**Parameters**

* `(string) $name`
: Var name  

**Return Values**

`bool`




<hr />


### PropertiesSupport::__set  

**Description**

```php
public __set (string $name, mixed $value)
```

Magic function to work with properties as class variables (set them) 

 

**Parameters**

* `(string) $name`
: Var name  
* `(mixed) $value`
: New value  

**Return Values**

`void`


<hr />


### PropertiesSupport::assignVar  

**Description**

```php
public assignVar (string $key, mixed $value)
```

assign a value to a variable 

 

**Parameters**

* `(string) $key`
: name of the variable to assign  
* `(mixed) $value`
: value to assign  

**Return Values**

`void`


<hr />


### PropertiesSupport::assignVars  

**Description**

```php
public assignVars (array $values)
```

Assigns values from array to vars 

 

**Parameters**

* `(array) $values`
: Assoc arary with keys and values to assign  

**Return Values**

`void`


<hr />


### PropertiesSupport::cleanVars  

**Description**

```php
public cleanVars (void)
```

Returns cleaned vars array 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />


### PropertiesSupport::doSetFieldAsRequired  

**Description**

```php
public doSetFieldAsRequired (string $key, bool $is_required)
```

Sets field as required 

 

**Parameters**

* `(string) $key`
: Var name  
* `(bool) $is_required`
: Is required?  

**Return Values**

`void`


<hr />


### PropertiesSupport::getChangedVars  

**Description**

```php
public getChangedVars (void)
```

Gets changes vars 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />


### PropertiesSupport::getDefaultVars  

**Description**

```php
public getDefaultVars (void)
```

Gets default values for all vars 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />


### PropertiesSupport::getProblematicVars  

**Description**

```php
public getProblematicVars (void)
```

Gets an array with required but not specified vars 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />


### PropertiesSupport::getValues  

**Description**

```php
public getValues (mixed $keys, string $format, int $maxDepth)
```

Returns the values of the specified variables 

 

**Parameters**

* `(mixed) $keys`
: An array containing the names of the keys to retrieve, or null to get all of them  
* `(string) $format`
: Format to use (see getVar)  
* `(int) $maxDepth`
: Maximum level of recursion to use if some vars are objects themselves  

**Return Values**

`array`

> associative array of key->value pairs


<hr />


### PropertiesSupport::getVar  

**Description**

```php
public getVar (string $name, string $format)
```

Returns a specific variable for the object in a proper format 

 

**Parameters**

* `(string) $name`
: key of the object's variable to be returned  
* `(string) $format`
: format to use for the output  

**Return Values**

`mixed`

> formatted value of the variable


<hr />


### PropertiesSupport::getVarForDisplay  

**Description**

```php
public getVarForDisplay (string $name)
```

Gets var value for displaying 

 

**Parameters**

* `(string) $name`

**Return Values**

`mixed`




<hr />


### PropertiesSupport::getVarForEdit  

**Description**

```php
public getVarForEdit (string $name)
```

Gets var value for editing 

 

**Parameters**

* `(string) $name`

**Return Values**

`mixed`




<hr />


### PropertiesSupport::getVarForForm  

**Description**

```php
public getVarForForm (string $name)
```

Gets var value for form 

 

**Parameters**

* `(string) $name`

**Return Values**

`mixed`




<hr />


### PropertiesSupport::getVarInfo  

**Description**

```php
public getVarInfo (string $key, string $info, mixed $default)
```

Returns array of vars or only one var (if name specified) with selected info field 

 

**Parameters**

* `(string) $key`
: Var name  
* `(string) $info`
: Var info to get  
* `(mixed) $default`
: Default response  

**Return Values**

`mixed`




<hr />


### PropertiesSupport::getVarNames  

**Description**

```php
public getVarNames (void)
```

Return array of properties names 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />


### PropertiesSupport::getVars  

**Description**

```php
public getVars (void)
```

returns all variables for the object 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`array`

> associative array of key->value pairs


<hr />


### PropertiesSupport::initCommonVar  

**Description**

```php
public initCommonVar (string $varname, bool $displayOnForm, string $default)
```

Inits common var 

 

**Parameters**

* `(string) $varname`
: Var name  
* `(bool) $displayOnForm`
: Display on form  
* `(string) $default`
: Default value  

**Return Values**

`void`


<hr />


### PropertiesSupport::isChanged  

**Description**

```php
public isChanged (void)
```

If is object variables has been changed? 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />


### PropertiesSupport::setVar  

**Description**

```php
public setVar (string $name, mixed $value, array $options)
```

Sets var value 

 

**Parameters**

* `(string) $name`
: Var name  
* `(mixed) $value`
: New value  
* `(array) $options`
: Options to apply when settings values  

**Return Values**

`void`


<hr />


### PropertiesSupport::setVarInfo  

**Description**

```php
public setVarInfo (string $key, string $info, mixed $value)
```

Sets var info 

 

**Parameters**

* `(string) $key`
: Var name  
* `(string) $info`
: Var option  
* `(mixed) $value`
: Options value  

**Return Values**

`void`


<hr />


### PropertiesSupport::setVars  

**Description**

```php
public setVars (array $var_arr, bool $not_gpc)
```

Assign values to multiple variables in a batch 

 

**Parameters**

* `(array) $var_arr`
: associative array of values to assign  
* `(bool) $not_gpc`

**Return Values**

`void`


<hr />


### PropertiesSupport::toArray  

**Description**

```php
public toArray (void)
```

Returns properties as key-value array 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />

