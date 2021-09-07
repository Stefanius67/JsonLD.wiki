<a name="jsonldarticle"></a>
Full name:     **\SKien\JsonLD\JsonLDArticle**    
Parent class:    **[\SKien\JsonLD\JsonLD](./Class-JsonLD)**  

---

### Adding structured data to your news, blog or other info article page.

### required properties:
#### author
Person or Organization

#### datePublished
Date and time the article was first published. The information is given in
ISO 8601 format. The date may not change later. It is recommended to
include the hour in the time stamp in addition to the day. The dateModified
value must be after the datePublished value.

#### headline
The headline of the article. Headlines cannot be longer than 110 characters.

#### image
#### publisher
(Type: Organization) Publisher of the article.
 - publisher.name
 - publisher.logo
 - publisher.logo.url

### recomended properties:
#### dateModified
Date and time the article was last modified. The information is given in
ISO 8601 format. The dateModified must be after the datePublished value.

#### mainEntityOfPage
The canonical URL of the article page. Specify this property if the
article is the main topic of the article page.


**See Also:**
- <a target="_blank" href="https://developers.google.com/search/docs/data-types/article">https://developers.google.com/search/docs/data-types/article</a> 
- <a target="_blank" href="https://schema.org/Article">https://schema.org/Article</a> 





## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Initializes a JsonLD object for article.|
| [addImage](#addimage) |Add an image.|
| [buildAdress](#buildadress) |Build a postal adress object.|
| [buildContactPoint](#buildcontactpoint) |Build a contact point object.|
| [buildImageObject](#buildimageobject) |Build ImageObject property.|
| [buildLocation](#buildlocation) |Build a location object.|
| [getHTMLHeadTag](#gethtmlheadtag) |Get complete tag for the HTML head.|
| [getJson](#getjson) |Get the resulting json object.|
| [getObject](#getobject) |Get the array object.|
| [setAuthor](#setauthor) |Set the authors name|
| [setDescription](#setdescription) |Set description text.|
| [setInfo](#setinfo) |Set infos to the article obn this page.|
| [setLocation](#setlocation) |Set location for the object.|
| [setLogo](#setlogo) |Set the logo of the organization.|
| [setProperty](#setproperty) |Set the property to value of given type.|
| [setPublisher](#setpublisher) |Set the publisher of the article.|
| [strTruncateEllipsis](#strtruncateellipsis) |Truncate string to max length and add 'ellipsis' (...) at the end.|

## Methods

### __construct
Initializes a JsonLD object for article.

```php
public JsonLDArticle::__construct(string $strType = 'NewsArticle')
```
Set the main entity of the page to
WebPage with @id = $_SERVER['HTTP_HOST'] . $_SERVER['REQUEST_URI']

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strType` | **string**  |  |


[[go to top]](#jsonldarticle)

---
### setAuthor
Set the authors name

```php
public JsonLDArticle::setAuthor(string $strAuthor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAuthor` | **string**  |  |


[[go to top]](#jsonldarticle)

---
### setInfo
Set infos to the article obn this page.

```php
public JsonLDArticle::setInfo(string $strHeadline, string $strDescription, mixed $published, mixed $modified = null) : void

```
Headlines cannot be longer than 110 characters. Longer text will be truncated with ellipsis (...)

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strHeadline` | **string**  |  |
| `strDescription` | **string**  |  |
| `published` | **mixed**  | can be string (format YYYY-MM-DD HH:ii:ss), int (unixtimestamp) or DateTime - object |
| `modified` | **mixed**  | can be string (format YYYY-MM-DD HH:ii:ss), int (unixtimestamp) or DateTime - object |


[[go to top]](#jsonldarticle)

---
### setLogo
Set the logo of the organization.

```php
public JsonLDArticle::setLogo(string $strLogoURL) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLogoURL` | **string**  |  |


[[go to top]](#jsonldarticle)

---
### setPublisher
Set the publisher of the article.

```php
public JsonLDArticle::setPublisher(string $strName, string $strEMail = '', string $strPhone = '') : void

```
Name is mandatory.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |
| `strEMail` | **string**  |  |
| `strPhone` | **string**  |  |


[[go to top]](#jsonldarticle)

---


## Inherited methods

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


[[go to top]](#jsonldarticle)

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

[[go to top]](#jsonldarticle)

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

[[go to top]](#jsonldarticle)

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

[[go to top]](#jsonldarticle)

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

[[go to top]](#jsonldarticle)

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



[[go to top]](#jsonldarticle)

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



[[go to top]](#jsonldarticle)

---
### getObject
Get the array object.

```php
public JsonLD::getObject() : array

```



**Return Type:** *array*



[[go to top]](#jsonldarticle)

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


[[go to top]](#jsonldarticle)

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


[[go to top]](#jsonldarticle)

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


[[go to top]](#jsonldarticle)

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



[[go to top]](#jsonldarticle)

---

