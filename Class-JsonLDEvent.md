<a name="jsonldevent"></a>
Full name:     **\SKien\JsonLD\JsonLDEvent**    
Parent class:    **[\SKien\JsonLD\JsonLD](./Class-JsonLD)**  

---

### Adding structured data to any of your event pages.

### Avoid marking non-events as events:
 - Don’t promote non-event products or services such as
     "Trip package: San Diego/LA, 7 nights" as events.
 - Don’t add short-term discounts or purchase opportunities, such as:
     "Concert — buy your tickets now," or "Concert - 50% off until Saturday."
 - Don’t mark business hours as events, such as:
     "Adventure park open 8 AM to 5PM."
 - Don't mark coupons or vouchers as events, such as:
     "5% off your first order."

### Mark up multi-day events correctly:
 - If your event or ticket info is for an event that runs over several
   days, specify both the start and end dates of the event.
 - If there are several different performances across different days, each
   with individual tickets, add a separate Event element for each performance.

### required properties:
 - name
 - startdate
 - location

### recomended properties:
 - enddate
 - eventAttendanceMode (will be set automaticaly)
 - eventStatus
 - image
 - description
 - offers
 - organizer
 - performer


**See Also:**
- <a target="_blank" href="https://developers.google.com/search/docs/data-types/event">https://developers.google.com/search/docs/data-types/event</a> 
- <a target="_blank" href="https://schema.org/Event">https://schema.org/Event</a> 



## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="event_scheduled">`EVENT_SCHEDULED`|The event is scheduled (default value for the status)|
|<a name="event_cancelled">`EVENT_CANCELLED`|The event is cancelled|
|<a name="event_moved_online">`EVENT_MOVED_ONLINE`|The event moved to online event|
|<a name="event_postponed">`EVENT_POSTPONED`|The event is postponed|
|<a name="event_rescheduled">`EVENT_RESCHEDULED`|The event is re-scheduled|
|<a name="available_in_stock">`AVAILABLE_IN_STOCK`|Tickets available in stock|
|<a name="available_sold_out">`AVAILABLE_SOLD_OUT`|No more tickets of this categorie available|
|<a name="available_pre_order">`AVAILABLE_PRE_ORDER`|Tickets can be pre ordered|
|<a name="organization">`ORGANIZATION`|Event is performed/organized by person(s)|
|<a name="group">`GROUP`|Event is performed/organized by group|
|<a name="person">`PERSON`|Event is performed/organized by person(s)|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Initializes a JsonLD object for article.|
| [addImage](#addimage) |Add an image.|
| [addOffer](#addoffer) |Add offer for tickets to the event.|
| [addPerformer](#addperformer) |Add performer of the event.|
| [buildAdress](#buildadress) |Build a postal adress object.|
| [buildContactPoint](#buildcontactpoint) |Build a contact point object.|
| [buildImageObject](#buildimageobject) |Build ImageObject property.|
| [buildLocation](#buildlocation) |Build a location object.|
| [getHTMLHeadTag](#gethtmlheadtag) |Get complete tag for the HTML head.|
| [getJson](#getjson) |Get the resulting json object.|
| [getObject](#getobject) |Get the array object.|
| [setAdress](#setadress) |* Set postal adress of the business.|
| [setDescription](#setdescription) |Set description text.|
| [setInfo](#setinfo) |Set the main infos for the event.|
| [setLocation](#setlocation) |Set location for the object.|
| [setOrganizer](#setorganizer) |Set organizer of the event.|
| [setProperty](#setproperty) |Set the property to value of given type.|
| [setStatus](#setstatus) |Set the staus of the event.|
| [setVirtualLocation](#setvirtuallocation) |Set the virlual location of the event.|
| [strTruncateEllipsis](#strtruncateellipsis) |Truncate string to max length and add 'ellipsis' (...) at the end.|

## Methods

### __construct
Initializes a JsonLD object for article.

```php
public JsonLDEvent::__construct()
```




[[go to top]](#jsonldevent)

---
### addOffer
Add offer for tickets to the event.

```php
public JsonLDEvent::addOffer(string $strName, float $dftPrice, string $strCur, string $strAvailable = self::AVAILABLE_IN_STOCK, mixed $validFrom = null, string $strURL = '') : void

```
Valid values for $strAvailable are one of
- self::AVAILABLE_IN_STOCK
- self::AVAILABLE_SOLD_OUT
- self::AVAILABLE_PRE_ORDER

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | Description or categorie of the ticket |
| `dftPrice` | **float**  | Price (should include service charges and fees) |
| `strCur` | **string**  | The 3-letter currency code. |
| `strAvailable` | **string**  | Availability |
| `validFrom` | **mixed**  | Offer valid from, may be string (format YYYY-MM-DD HH:ii:ss), int (unixtimestamp) or DateTime - object |
| `strURL` | **string**  | landing page that clearly and predominantly provides the opportunity to buy a ticket |


[[go to top]](#jsonldevent)

---
### addPerformer
Add performer of the event.

```php
public JsonLDEvent::addPerformer(string $strName, string $strURL = '', string $strType = self::GROUP) : void

```
Valid values for $strType are one of
- self::GROUP
- self::PERSON
- self::ORGANIZATION

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |
| `strURL` | **string**  |  |
| `strType` | **string**  |  |


[[go to top]](#jsonldevent)

---
### setAdress
* Set postal adress of the business.

```php
public JsonLDEvent::setAdress(string $strStreet, string $strPostcode, string $strCity, string $strRegion = '', string $strCountry = '') : void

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


[[go to top]](#jsonldevent)

---
### setInfo
Set the main infos for the event.

```php
public JsonLDEvent::setInfo(string $strName, mixed $start, mixed $end = null) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |
| `start` | **mixed**  | can be string (format YYYY-MM-DD HH:ii:ss), int (unixtimestamp) or DateTime - object |
| `end` | **mixed**  | can be string (format YYYY-MM-DD HH:ii:ss), int (unixtimestamp) or DateTime - object |


[[go to top]](#jsonldevent)

---
### setOrganizer
Set organizer of the event.

```php
public JsonLDEvent::setOrganizer(string $strName, string $strURL = '', string $strType = self::ORGANIZATION) : void

```
Valid values for $strType are one of
- self::GROUP
- self::PERSON
- self::ORGANIZATION

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |
| `strURL` | **string**  |  |
| `strType` | **string**  |  |


[[go to top]](#jsonldevent)

---
### setStatus
Set the staus of the event.

```php
public JsonLDEvent::setStatus(string $strStatus, mixed $prevstart = null) : void

```
Valid values are one of
- self::EVENT_SCHEDULED
- self::EVENT_CANCELLED
- self::EVENT_MOVED_ONLINE
- self::EVENT_POSTPONED
- self::EVENT_RESCHEDULED
If the event has been canceled or postponed, don't remove or change other
properties (for example, don't remove startDate or location) instead, keep all
values as the same as they were before the cancelation, and only update the
eventStatus.
If the event has been postponed to a later date, but the date isn't known yet,
Keep the original date in the startDate of the event until you know when the
event will take place. Once you know the new date information, change the
eventStatus to EventRescheduled and update the startDate and endDate with the
new date information. Optionally, you can also mark the eventStatus field as
rescheduled and add the previousStartDate.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStatus` | **string**  |  |
| `prevstart` | **mixed**  | can be string (format YYYY-MM-DD HH:ii:ss), int (unixtimestamp) or DateTime - object |


[[go to top]](#jsonldevent)

---
### setVirtualLocation
Set the virlual location of the event.

```php
public JsonLDEvent::setVirtualLocation(string $strURL) : void

```
If the event is happening online, use this method instead of setLocation() / setAdress().
If an event has a mix of online and physical location components, FIRST call
setLocation() / setAdress() for the physical component and THEN call setVirtualLocation().

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strURL` | **string**  |  |


[[go to top]](#jsonldevent)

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


[[go to top]](#jsonldevent)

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

[[go to top]](#jsonldevent)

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

[[go to top]](#jsonldevent)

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

[[go to top]](#jsonldevent)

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

[[go to top]](#jsonldevent)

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



[[go to top]](#jsonldevent)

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



[[go to top]](#jsonldevent)

---
### getObject
Get the array object.

```php
public JsonLD::getObject() : array

```



**Return Type:** *array*



[[go to top]](#jsonldevent)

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


[[go to top]](#jsonldevent)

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


[[go to top]](#jsonldevent)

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


[[go to top]](#jsonldevent)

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



[[go to top]](#jsonldevent)

---

