<a name="jsonld"></a>
Full name:     **\SKien\JsonLD\JsonLD**    

---

### Base class of the package.

The class provides all basic functions for generating valid JsonLD objects of
different types.


**See Also:**
- <a target="_blank" href="https://search.google.com/structured-data/testing-tool">https://search.google.com/structured-data/testing-tool</a> 
- <a target="_blank" href="https://developers.google.com/search/docs/guides/sd-policies">https://developers.google.com/search/docs/guides/sd-policies</a> 
- <a target="_blank" href="https://www.w3.org/TR/json-ld11/">https://www.w3.org/TR/json-ld11/</a> 



## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="local_business">`LOCAL_BUSINESS`|type: LocalBusiness or subtype|
|<a name="article">`ARTICLE`|type: Article, NewsArticle,|
|<a name="event">`EVENT`|type: Event|
|<a name="validation_types">`VALIDATION_TYPES`|<b>constants for validation type</b>|
|<a name="string">`STRING`|internal validation for string|
|<a name="date">`DATE`|internal validation for date|
|<a name="time">`TIME`|internal validation for time|
|<a name="email">`EMAIL`|internal validation for e-mail|
|<a name="url">`URL`|internal validation for url|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Instanciation of JsonLD object.|
| [addImage](#addimage) |Add an image.|
| [buildAdress](#buildadress) |Build a postal adress object.|
| [buildContactPoint](#buildcontactpoint) |Build a contact point object.|
| [buildImageObject](#buildimageobject) |Build ImageObject property.|
| [buildLocation](#buildlocation) |Build a location object.|
| [getHTMLHeadTag](#gethtmlheadtag) |Get complete tag for the HTML head.|
| [getJson](#getjson) |Get the resulting json object.|
| [getObject](#getobject) |Get the array object.|
| [setDescription](#setdescription) |Set description text.|
| [setLocation](#setlocation) |Set location for the object.|
| [setProperty](#setproperty) |Set the property to value of given type.|
| [strTruncateEllipsis](#strtruncateellipsis) |Truncate string to max length and add 'ellipsis' (...) at the end.|

## Methods

### __construct
Instanciation of JsonLD object.

```php
public JsonLD::__construct(int $iType, string $strType, bool $bIsChild = false)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iType` | **int**  | internal type |
| `strType` | **string**  | type for JsonLD |
| `bIsChild` | **bool**  |  |


[[go to top]](#jsonld)

---
### addImage
Add an image.

```php
public JsonLD::addImage(string $strImageURL) : void

```
Multiple images are supported. Only existing images can be set.
Pixel size (width/height) is detected from image file.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strImageURL` | **string**  |  |


[[go to top]](#jsonld)

---
### buildAdress
Build a postal adress object.

```php
public JsonLD::buildAdress(string $strStreet, string $strPostcode, string $strCity, string $strRegion = '', string $strCountry = '') : string[]

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStreet` | **string**  |  |
| `strPostcode` | **string**  |  |
| `strCity` | **string**  |  |
| `strRegion` | **string**  |  |
| `strCountry` | **string**  |  |

**Return Type:** *string[]*

array containing the property

[[go to top]](#jsonld)

---
### buildContactPoint
Build a contact point object.

```php
public JsonLD::buildContactPoint(string $strType, string $strEMail, string $strPhone) : string[]

```
The type must not contain any predefiend value, it is to describe the contact.
(i.e. 'Information', 'Hotline', 'Customer Service', 'Administration'...)

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strType` | **string**  |  |
| `strEMail` | **string**  |  |
| `strPhone` | **string**  |  |

**Return Type:** *string[]*

array containing the property or null if invalid URL

[[go to top]](#jsonld)

---
### buildImageObject
Build ImageObject property.

```php
public JsonLD::buildImageObject(string $strURL) : string[]

```
Logos and images are defiend as ImageObject.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strURL` | **string**  | URL to a valid image (PNG, GIF, JPG) |

**Return Type:** *string[]*

array containing the property or null if invalid URL

[[go to top]](#jsonld)

---
### buildLocation
Build a location object.

```php
public JsonLD::buildLocation(string $strName, string|float $latitude, string|float $longitude, string $strMap) : array

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | Name for the location |
| `latitude` | **string &#124; float**  |  |
| `longitude` | **string &#124; float**  |  |
| `strMap` | **string**  | URL to map show the location |

**Return Type:** *array*

array containing the property or null if invalid URL

[[go to top]](#jsonld)

---
### getHTMLHeadTag
Get complete tag for the HTML head.

```php
public JsonLD::getHTMLHeadTag(bool $bPrettyPrint = false) : string

```
(including <script></script>)

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bPrettyPrint` | **bool**  |  |

**Return Type:** *string*



[[go to top]](#jsonld)

---
### getJson
Get the resulting json object.

```php
public JsonLD::getJson(bool $bPrettyPrint = false) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bPrettyPrint` | **bool**  |  |

**Return Type:** *string*



[[go to top]](#jsonld)

---
### getObject
Get the array object.

```php
public JsonLD::getObject() : array

```



**Return Type:** *array*



[[go to top]](#jsonld)

---
### setDescription
Set description text.

```php
public JsonLD::setDescription(string $strDescription) : void

```
Usable for all JsonLD types.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDescription` | **string**  |  |


[[go to top]](#jsonld)

---
### setLocation
Set location for the object.

```php
public JsonLD::setLocation(string $strName, string|float $latitude, string|float $longitude, string $strMap = '') : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | Name for the location |
| `latitude` | **string &#124; float**  | latidude |
| `longitude` | **string &#124; float**  | longitude |
| `strMap` | **string**  | URL to a map that shows the location |


[[go to top]](#jsonld)

---
### setProperty
Set the property to value of given type.

```php
public JsonLD::setProperty(string $strName, string $strValue, int $iType = self::STRING) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |
| `strValue` | **string**  |  |
| `iType` | **int**  |  |


[[go to top]](#jsonld)

---
### strTruncateEllipsis
Truncate string to max length and add 'ellipsis' (...) at the end.

```php
public static JsonLD::strTruncateEllipsis(string $strText, int $iMaxLen, bool $bHardBreak = false) : string

```
Truncation can be made 'hard' or 'soft' (default). Hard break menas, the text is
cut off at $iMaxLen-3 characters and '...' appended. In the case of
a soft break, the text is cut off after the last word that fits within
the maximum length and the '...' is added.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strText` | **string**  |  |
| `iMaxLen` | **int**  |  |
| `bHardBreak` | **bool**  |  |

**Return Type:** *string*



[[go to top]](#jsonld)

---

