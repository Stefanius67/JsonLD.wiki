<a name="jsonldlocalbusiness"></a>
Full name:     **\SKien\JsonLD\JsonLDLocalBusiness**    
Parent class:    **[\SKien\JsonLD\JsonLD](./Class-JsonLD)**  

---

### Publish your local business structured data.

Here you can tell Google about your business hours, different departments
within a business, reviews for your business, and more.

### required properties:
 - @id
   - [setURL()](#seturl)
 - PostalAddress
   - [setAdress()](#setadress)
 - name
   - [setInfo()](#setinfo)
 - telephone

### recommended properties:
 - url
 - geolocation
 - priceRange
 - openingHours
 - servesCuisine (recommended for 'FoodEstablishment' and subtypes of it)
 - logo
 - image

### additional poroperties

#### aggregateRating (NOT supported so far)
The average rating of the local company, based on multiple ratings and
reviews. Review the guidelines for review snippets and the list of required
and recommended attributes for overall ratings.

#### department(s)
(Type: nested LocalBusiness)
Nested element(s) for department(s). In this table you can define any
properties for a department.
Note: The id MUST differ from the id of the main business!
Additional guidelines: Enter the business name with the department name
in the following format:
       {store name} {department name}
Example:
       gMart and gMart Pharmacy.

#### menu-card URL (NOT supported so far)
The fully qualified URL of the menu (for 'FoodEstablishment' and subtypes of it)

#### review (NOT supported so far)
A review of the local company. Please refer to the guidelines for review
snippets and the list of required and recommended properties for reviews.


**See Also:**
- <a target="_blank" href="https://developers.google.com/search/docs/data-types/local-business">https://developers.google.com/search/docs/data-types/local-business</a> 
- <a target="_blank" href="https://schema.org/Organization">https://schema.org/Organization</a> 
- <a target="_blank" href="https://schema.org/LocalBusiness">https://schema.org/LocalBusiness</a> 





## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Initializes a JsonLD object for local business.|
| [addContact](#addcontact) |Add a contact to the Object.|
| [addContactLanguage](#addcontactlanguage) |Add language to contact.|
| [addDepartment](#adddepartment) |Add department to the object.|
| [addImage](#addimage) |Add an image.|
| [addLanguage](#addlanguage) |Add valid language.|
| [addOpeningHours](#addopeninghours) |Extended method to set opening hours.|
| [addSameAs](#addsameas) |Add URL of a reference Web page that unambiguously indicates the organizations identity.|
| [buildAdress](#buildadress) |Build a postal adress object.|
| [buildContactPoint](#buildcontactpoint) |Build a contact point object.|
| [buildImageObject](#buildimageobject) |Build ImageObject property.|
| [buildLocation](#buildlocation) |Build a location object.|
| [getHTMLHeadTag](#gethtmlheadtag) |Get complete tag for the HTML head.|
| [getJson](#getjson) |Get the resulting json object.|
| [getObject](#getobject) |Get the array object.|
| [setAdress](#setadress) |Set postal adress of the business.|
| [setDescription](#setdescription) |Set description text.|
| [setInfo](#setinfo) |Set base informations about the organisation.|
| [setLocation](#setlocation) |Set location for the object.|
| [setLogo](#setlogo) |Set the logo of the organization.|
| [setOpeningHours](#setopeninghours) |Short method to set opening hours.|
| [setPriceRange](#setpricerange) |The price range of the business, for example $$$.|
| [setProperty](#setproperty) |Set the property to value of given type.|
| [setServesCuisine](#setservescuisine) |Recommended for 'FoodEstablishment' and subtypes of it.|
| [setURL](#seturl) |Set URL and id of the page.|
| [strTruncateEllipsis](#strtruncateellipsis) |Truncate string to max length and add 'ellipsis' (...) at the end.|

## Methods

### __construct
Initializes a JsonLD object for local business.

```php
public JsonLDLocalBusiness::__construct(string $strType = 'Organization', bool $bIsChild = false)
```
Current host is set as URL and internal @id. In most cases this setting
should be correct. If different information is required, this setting
can be changed using the setURL() method.
> Valid values for 'strType' can be found in [Local Business Types](./Local-Business-Types)

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strType` | **string**  |  |
| `bIsChild` | **bool**  |  |


[[go to top]](#jsonldlocalbusiness)

---
### addContact
Add a contact to the Object.

```php
public JsonLDLocalBusiness::addContact(string $strType, string $strEMail = '', string $strPhone = '') : int

```
The type must not contain any predefiend value, use it to describe the contact.
(i.e. 'Information', 'Hotline', 'Customer Service', 'Administration', ...)

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strType` | **string**  |  |
| `strEMail` | **string**  |  |
| `strPhone` | **string**  |  |

**Return Type:** *int*

index of the added contact point

[[go to top]](#jsonldlocalbusiness)

---
### addContactLanguage
Add language to contact.

```php
public JsonLDLocalBusiness::addContactLanguage(int $iContact, string $strLang) : void

```
Multiple languages can be set for one contact.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iContact` | **int**  | index of the contact (returned by addContact()) |
| `strLang` | **string**  | language in IETF BCP 47 format |


**See Also:**
- [\SKien\JsonLD\JsonLDLocalBusiness::addLanguage()](Class-JsonLDLocalBusiness#addlanguage)

[[go to top]](#jsonldlocalbusiness)

---
### addDepartment
Add department to the object.

```php
public JsonLDLocalBusiness::addDepartment(\SKien\JsonLD\JsonLDLocalBusiness $oDepartment) : void

```
Create a separate LocalBusiness object for each department you want to publish with
parameter `$bIsChild` of the constructor set tt `true`.
> <b>Important: </b><br/>
> !!! The id for each department MUST be set manually and MUST differ
from the id of the main (parent) object! <br/>
> <b>Additional guideline: </b><br/>
> Enter the business name with the department name in the following format: <br/>
> <i><b>{store name} {department name} </b> (i.e. 'MyCompany' and 'MyCompany Logistics'</i>.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oDepartment` | **\SKien\JsonLD\JsonLDLocalBusiness**  |  |


[[go to top]](#jsonldlocalbusiness)

---
### addLanguage
Add valid language.

```php
public JsonLDLocalBusiness::addLanguage(string $strLang) : void

```
Multiple languages can be set for one business object.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLang` | **string**  | language in IETF BCP 47 format |


**See Also:**
- <a target="_blank" href="https://www.w3.org/International/articles/language-tags/">https://www.w3.org/International/articles/language-tags/</a> 
- <a target="_blank" href="https://www.w3.org/International/questions/qa-choosing-language-tags">https://www.w3.org/International/questions/qa-choosing-language-tags</a> 
- <a target="_blank" href="https://tools.ietf.org/html/bcp47">https://tools.ietf.org/html/bcp47</a> 
- <a target="_blank" href="https://schneegans.de/lv/">https://schneegans.de/lv/</a> 
- <a target="_blank" href="https://www.npmjs.com/package/bcp47-validate">https://www.npmjs.com/package/bcp47-validate</a> 

[[go to top]](#jsonldlocalbusiness)

---
### addOpeningHours
Extended method to set opening hours.

```php
public JsonLDLocalBusiness::addOpeningHours(int[] $aWeekdays, string $timeOpens, string $timeCloses) : int

```
<b>!! Don't use together with short version `setOpeningHours()`! </b>
Multiple definitions may be set. <br/>
e.g.: <br/>
<pre><code>Mo     8:00...12:00, 13:00...17:30
Tu     8:00...12:00, 13:00...17:30
We     8:00...12:00
Th     8:00...12:00
Fr     8:00...12:00, 13:00...17:30

addOpeningHours([1,1,1,1,1,0,0],  '8:00', '12:00');
addOpeningHours([1,1,0,0,1,0,0], '13:00', '17:30');
</code></pre>
<br/>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aWeekdays` | **int[]**  | array containing 7 elements for each weekday (0-> Monday) |
| `timeOpens` | **string**  | time opens |
| `timeCloses` | **string**  | time closes |

**Return Type:** *int*

index of the added opening hours specification

[[go to top]](#jsonldlocalbusiness)

---
### addSameAs
Add URL of a reference Web page that unambiguously indicates the organizations identity.

```php
public JsonLDLocalBusiness::addSameAs(string $strURL) : void

```
E.g. the URL of the organizations social media page(s)
- facebook
- twitter
- instagramm
- wikipedia
- ...

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strURL` | **string**  |  |


[[go to top]](#jsonldlocalbusiness)

---
### setAdress
Set postal adress of the business.

```php
public JsonLDLocalBusiness::setAdress(string $strStreet, string $strPostcode, string $strCity, string $strRegion = '', string $strCountry = '') : void

```
Here it makes sense to enter as many properties as possible. The more you
specify, the more informative the result will be for users.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStreet` | **string**  |  |
| `strPostcode` | **string**  |  |
| `strCity` | **string**  |  |
| `strRegion` | **string**  | (default: '') |
| `strCountry` | **string**  | (default: '') |


[[go to top]](#jsonldlocalbusiness)

---
### setInfo
Set base informations about the organisation.

```php
public JsonLDLocalBusiness::setInfo(string $strName, string $strEMail = '', string $strPhone = '') : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | mandatory property |
| `strEMail` | **string**  | recommended property |
| `strPhone` | **string**  | recommended property |


[[go to top]](#jsonldlocalbusiness)

---
### setLogo
Set the logo of the organization.

```php
public JsonLDLocalBusiness::setLogo(string $strLogoURL) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLogoURL` | **string**  | URL to a valid image (PNG, GIF, JPG) |


[[go to top]](#jsonldlocalbusiness)

---
### setOpeningHours
Short method to set opening hours.

```php
public JsonLDLocalBusiness::setOpeningHours(string $strOpeningHours) : void

```
Only set string like i.e. 'Mo.-Fr. 08:00-12:00 13:00-17:30'.
Don't use together with extended version addOpeningHours()!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strOpeningHours` | **string**  |  |


[[go to top]](#jsonldlocalbusiness)

---
### setPriceRange
The price range of the business, for example $$$.

```php
public JsonLDLocalBusiness::setPriceRange(string $strPriceRange) : void

```
Used by 'LocalBusinesses' and all subtypes of it. If you look closely, plain
text is ambiguous in this context... <br/>
Haven't really found any good explanation, how to use this property - anyway, google
mark it as recomended for 'LocalBusinesses' - just set it to some value ('$', ...).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPriceRange` | **string**  |  |


[[go to top]](#jsonldlocalbusiness)

---
### setServesCuisine
Recommended for 'FoodEstablishment' and subtypes of it.

```php
public JsonLDLocalBusiness::setServesCuisine(string $strServesCuisine) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strServesCuisine` | **string**  |  |


[[go to top]](#jsonldlocalbusiness)

---
### setURL
Set URL and id of the page.

```php
public JsonLDLocalBusiness::setURL(string $strURL, string $strId = '') : void

```
Empty $strId will be set to $strURL. In the constructor the URL and Id is set
to the current host. Deviating values must most case only be set for departments
or if it is a special subpage of an Internet presence that is treated
differently from the main page.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strURL` | **string**  |  |
| `strId` | **string**  |  |


[[go to top]](#jsonldlocalbusiness)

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


[[go to top]](#jsonldlocalbusiness)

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

[[go to top]](#jsonldlocalbusiness)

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

[[go to top]](#jsonldlocalbusiness)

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

[[go to top]](#jsonldlocalbusiness)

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

[[go to top]](#jsonldlocalbusiness)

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



[[go to top]](#jsonldlocalbusiness)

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



[[go to top]](#jsonldlocalbusiness)

---
### getObject
Get the array object.

```php
public JsonLD::getObject() : array

```



**Return Type:** *array*



[[go to top]](#jsonldlocalbusiness)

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


[[go to top]](#jsonldlocalbusiness)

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


[[go to top]](#jsonldlocalbusiness)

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


[[go to top]](#jsonldlocalbusiness)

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



[[go to top]](#jsonldlocalbusiness)

---

