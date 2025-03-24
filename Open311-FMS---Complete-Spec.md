This page details the full spec for Open311 GeoReport with mySociety's proposed
extensions. The standard Open311 GeoReport specification is available on
the [Open311 wiki](https://wiki.open311.org/GeoReport_v2).

Please also see/consider https://github.com/mysociety/fixmystreet/wiki/Open311-FMS-Additional-states for extending beyond "open" and "closed" states.

An OpenAPI/Swagger version of this document can be found at
https://pages.mysociety.org/fixmystreet.com/open311-openapi/

## Service Discovery

GeoReport v2 and subsequent Open311 APIs are also required to have a standard service discovery file associated with them to provide routing between versions and types of APIs. See the Service Discovery page for details of the specification.

## Internationalization and Encoding

Date/time format
All date/time fields must be formatted in a common subset of ISO 8601 as per the w3 note. Timezone information (either Z meaning UTC, or an HH:MM offset from UTC) must be included.

Examples:

* `1994-11-05T08:15:30-05:00` corresponds to November 5, 1994, 8:15:30 am, US Eastern Standard Time.
* `1994-11-05T13:15:30Z` corresponds to the same instant.

## Encoding

UTF-8 is required everywhere.

All text returned by the service, whether in XML, JSON, or any other text-based content-type, MUST be encoded as UTF-8. Appropriate HTTP headers must be set, and the root element must be preceded with the XML declaration including the `encoding="UTF-8"` attribute. All text received by the service from the client will be assumed to be UTF-8 and must be decoded accordingly. Examples of the HTTP content-type headers for each format are shown below under Format Support.


## Format Support

XML is a required format, but JSON can be provided at the discretion of the API provider. The output formats supported by the provider are indicated through the Service Discovery formats field for the API endpoint being used. The client can specify the desired format by appending the format name to the resource. For example a GET request to `/services.xml` for `text/xml` output from the services resource and `/services/01.json` for `application/json` (RFC 4627) output for a specific service definition.

The HTTP content-type headers should look like this for each format:

* POST Service Request: `Content-Type: application/x-www-form-urlencoded; charset=utf-8`
* POST Service Request Update: `Content-Type: application/x-www-form-urlencoded; charset=utf-8`
* XML: `Content-Type: text/xml; charset=utf-8`
* JSON: `Content-Type: application/json; charset=utf-8`

## XML Support

XML for the API should be `Content-Type: text/xml`. The XML output currently defined is schemaless and without a namespace declaration. For now, extending the output with additional namespaces should be done at your own risk. To guarantee that all clients can support the XML output, it is recommended that you adhere to the specification strictly and do not include foreign tags or namespaces. It is also assumed that the default namespace is not specified, but if it must be specified, the XMLNS URI is the URL of the specification: https://wiki.open311.org/GeoReport_v2

## JSON Support

JSON for the API should be Content-Type: `application/json`. JSON support is based on a programmatic mapping of the XML format using the Spark Convention. This means that if you have an XML file, you can easily generate the JSON version with XSL. This can be done using a server side XSLT.

## Security

The use of HTTPS is mandatory.

# Definitions

### jurisdiction_id

As a means to allow this API to distinguish multiple jurisdictions within one API endpoint we've included a "jurisdiction_id" which will be the unique identifier for cities. It has been suggested that we use the jurisdiction's main website root url (without the www) as the "jurisdiction_id". For San Francisco, the jurisdiction_id is sfgov.org. Implementations can ignore this parameter and treat it as an "Optional Argument" if the implementation only serves one jurisdiction.

### Optional Arguments

"Optional" means that the response should be the same whether a parameter is passed and is empty or is not passed at all. A null parameter should be treated as equivalent to a non-declared parameter in processing the request.

# API methods

## GET Service List

<table class="method-table">
<tr>
<th scope="row"> Purpose </th>
<td> provide a list of acceptable 311 service request types and their associated service codes. These request types can be unique to the city/jurisdiction.  </td>
</tr>
<tr>
<th scope="row"> URL </th>
<td> https://[API endpoint]/services.[format] </td>
</tr>
<tr>
<th scope="row"> Sample URL </th>
<td>  https://api.city.gov/dev/v2/services.xml?jurisdiction_id=city.gov </td>
</tr>
<tr>
<th scope="row"> Formats </th>
<td>  XML (JSON available if denoted by <a href="/Service_Discovery" title="Service Discovery">Service Discovery</a>) </td>
</tr>
<tr>
<th scope="row"> HTTP Method </th>
<td> GET </td>
</tr>
<tr>
<th scope="row"> Requires API Key </th>
<td> No </td>
</tr>
</table>

### Required Arguments

<table class="spec-table arguments-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<td class="field">
<dl><dt> jurisdiction_id
</dt></dl>
</td>
<td> </td>
<td> <span style="color: red">This is only required if the endpoint serves multiple jurisdictions</span> </td>
</tr>
</table>

### Response

<table class="spec-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">services ⇊ </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">service ↴ </th>
</tr>
<tr>
<td class="field">
<dl><dt> service_code
</dt></dl>
</td>
<td> The unique identifier for the service request type </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> service_name
</dt></dl>
</td>
<td> The human readable name of the service request type </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt>  description
</dt></dl>
</td>
<td> A brief description of the service request type.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> metadata
</dt></dl>
</td>
<td> Determines whether there are additional form fields for this service type.  <ul><li> <span class="strict-value">true</span>: This service request type requires additional metadata so the client will need to make a call to the <a href="#get-service-definition">Service Definition</a> method. 
</li><li> <span class="strict-value">false</span>: No additional information is required and a call to the <a href="#get-service-definition">Service Definition</a> method is not needed.
</li></ul>
</td>
<td> Possible values: <span class="strict-value">true</span>, <span class="strict-value">false</span>.  </td>
</tr>
<tr>
<td class="field">
<dl><dt> type
</dt></dl>
</td>
<td> <ul><li> <span class="strict-value">realtime</span>: The service request ID will be returned immediately after the service request is submitted. 
</li><li> <span class="strict-value">batch</span>: A token will be returned immediately after the service request is submitted. This token can then be later used to return the service request ID. 
</li><li> <span class="strict-value">blackbox</span>: No service request ID will be returned after the service request is submitted
</li></ul>
</td>
<td> Possible values: <span class="strict-value">realtime</span>, <span class="strict-value">batch</span>, <span class="strict-value">blackbox</span>.  </td>
</tr>
<tr>
<td class="field">
<dl><dt> keywords
</dt></dl>
</td>
<td> A comma separated list of tags or keywords to help users identify the request type. This can provide synonyms of the service_name and group.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> group
</dt></dl>
</td>
<td> A category to group this service type within. This provides a way to group several service request types under one category such as "sanitation" </td>
<td> </td>
</tr>
</table>

### Possible Errors

The numbers represent the HTTP status code returned for each error type:

* 404 - jurisdiction_id provided was not found (specify in error response)
* 400 - jurisdiction_id was not provided (specify in error response)
* 400 - General service error  (Anything that fails during service list processing. The client will need to notify us) 

### Example response

    <?xml version="1.0" encoding="utf-8"?>
    <services>
      <service>
        <service_code>001</service_code>
        <service_name>Cans left out 24x7</service_name>
        <description>Garbage or recycling cans that have been left out for more than 24 hours after collection. Violators will be cited.</description>
        <metadata>true</metadata>
        <type>realtime</type>
        <keywords>lorem, ipsum, dolor</keywords>
        <group>sanitation</group>
      </service>
      <service>
        <service_code>002</service_code>
        <metadata>true</metadata>
        <type>realtime</type>
        <keywords>lorem, ipsum, dolor</keywords>
        <group>street</group>
        <service_name>Construction plate shifted</service_name>
        <description>Metal construction plate covering the street or sidewalk has been moved.</description>
      </service>
      <service>
        <service_code>003</service_code>
        <metadata>true</metadata>
        <type>realtime</type>
        <keywords>lorem, ipsum, dolor</keywords>
        <group>street</group>
        <service_name>Curb or curb ramp defect</service_name>
        <description>Sidewalk curb or ramp has problems such as cracking, missing pieces, holes, and/or chipped curb.</description>
      </service>
    </services>

## GET Service Definition

<table class="method-table">
<tr>
<th scope="row"> Conditional </th>
<td> Yes - <span style="font-weight&nbsp;: bold; color: red">This call is only necessary if the Service selected has metadata set as <i>true</i> from the <i>GET Services</i> response</span> </td>
</tr>
<tr>
<th scope="row"> Purpose </th>
<td> Define attributes associated with a service code. These attributes can be unique to the city/jurisdiction.  </td>
</tr>
<tr>
<th scope="row"> URL </th>
<td> https://[API endpoint]/services/[service_code].[format] </td>
</tr>
<tr>
<th scope="row"> Sample URL </th>
<td>  https://api.city.gov/dev/v2/services/033.xml?jurisdiction_id=city.gov </td>
</tr>
<tr>
<th scope="row"> Formats </th>
<td>  XML (JSON available if denoted by <a href="/Service_Discovery" title="Service Discovery">Service Discovery</a>) </td>
</tr>
<tr>
<th scope="row"> HTTP Method </th>
<td> GET </td>
</tr>
<tr>
<th scope="row"> Requires API Key </th>
<td> No </td>
</tr>
</table>

### Required Arguments

<table class="spec-table arguments-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<td class="field">
<dl><dt> jurisdiction_id
</dt></dl>
</td>
<td> </td>
<td> <span style="color: red">This is only required if the endpoint serves multiple jurisdictions</span> </td>
</tr>
<tr>
<td class="field">
<dl><dt> <span class="field-url">service_code</span>
</dt></dl>
</td>
<td> </td>
<td> The service_code is specified in the main URL path rather than an added query string parameter.  </td>
</tr>
</table>

### Response

<table class="spec-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">service_definition ↴ </th>
</tr>
<tr>
<td class="field">
<dl><dt> service_code
</dt></dl>
</td>
<td> Returns the service_code associated with the definition, the same one submitted for this call.  </td>
<td> </td>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">attributes ⇊ </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">attribute ↴ </th>
</tr>
<tr>
<td class="field">
<dl><dt> variable
</dt></dl>
</td>
<td> <ul><li> <span class="strict-value">true</span> denotes that user input is needed
</li><li> <span class="strict-value">false</span> means the attribute is only used to present information to the user within the description field
</li></ul>
</td>
<td> Possible values: <span class="strict-value">true</span>, <span class="strict-value">false</span>.  </td>
</tr>
<tr>
<td class="field">
<dl><dt>  code
</dt></dl>
</td>
<td> A unique identifier for the attribute </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> datatype
</dt></dl>
</td>
<td> Denotes the type of field used for user input.  <ul><li> <span class="strict-value">string</span>: A string of characters without line breaks. Represented in an HTML form using an &lt;input&gt; tag
</li><li> <span class="strict-value">number</span>: A numeric value. Represented in an HTML form using an &lt;input&gt; tag
</li><li> <span class="strict-value">datetime</span>: The input generated must be able to transform into a valid ISO 8601 date. Represented in an HTML form using &lt;input&gt; tags
</li><li> <span class="strict-value">text</span>:  A string of characters that may contain line breaks. Represented in an HTML form using an &lt;textarea&gt; tag
</li><li> <span class="strict-value">singlevaluelist</span>:  A set of predefined values (specified in this response) where only one value may be selected. Represented in an HTML form using the &lt;select&gt; and &lt;option&gt; tags
</li><li> <span class="strict-value">multivaluelist</span>:  A set of predefined values (specified in this response) where several values may be selected. Represented in an HTML form using the &lt;select multiple="multiple"&gt; and &lt;option&gt; tags
</li></ul>
</td>
<td> Options: <span class="strict-value">string</span>, <span class="strict-value">number</span>, <span class="strict-value">datetime</span>, <span class="strict-value">text</span>, <span class="strict-value">singlevaluelist</span>, <span class="strict-value">multivaluelist</span>.  </td>
</tr>
<tr>
<td class="field">
<dl><dt> required
</dt></dl>
</td>
<td> <ul><li> <span class="strict-value">true</span> means that the value is required to submit service request
</li><li> <span class="strict-value">false</span> means that the value not required.
</li></ul>
</td>
<td> Options: <span class="strict-value">true</span>, <span class="strict-value">false</span>.  </td>
</tr>
<tr>
<td class="field">
<dl><dt> datatype_description
</dt></dl>
</td>
<td> A description of the datatype which helps the user provide their input </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> order
</dt></dl>
</td>
<td> The sort order that the attributes will be presented to the user. 1 is shown first in the list.  </td>
<td> Any positive integer not used for other attributes in the same service_code </td>
</tr>
<tr>
<td class="field">
<dl><dt> automated
</dt></dl>
</td>
<td> <ul><li> Blank or missing means this is treated as a normal attribute</li>
<li><span class="strict-value">hidden_field</span> means that this attribute will be a hidden field
</li><li> <span class="strict-value">server_set</span> means that this attribute will not be used for user input, but must be handled by the Open311 submitting server
</li></ul>  </td>
<td> See <a href="https://github.com/mysociety/fixmystreet/wiki/Open311-FMS-Service-Definition-additions">Open311-FMS-Service-Definition-additions</a> for more information </td>
</tr>
<tr>
<td class="field">
<dl><dt> description
</dt></dl>
</td>
<td> An description of the attribute field with instructions for the user to find and identify the requested information </td>
<td> </td>
</tr>
<tr>
<th colspan="3" class="response-container" align="left"> values ⇊ </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left"> value ↴ </th>
</tr>
<tr>
<td class="field">
<dl><dt> key
</dt></dl>
</td>
<td> The unique identifier associated with an option for singlevaluelist or multivaluelist. This is analogous to the value attribute in an html option tag.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> name
</dt></dl>
</td>
<td> The human readable title of an option for singlevaluelist or multivaluelist. This is analogous to the innerhtml text node of an html option tag.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> disable_message
</dt></dl>
</td>
<td> Human readable text explaining why a report can not be made if this option
has been selected. If present, report can not be made on selecting this option  </td>
<td> Optional </td>
</tr>
</table>

### Possible Errors

The numbers represent the HTTP status code returned for each error type:

*  404 - service_code or jurisdiction_id provided were not found (specify in error response)
*  400 - service_code or jurisdiction_id was not provided (specify in error response)
*  400 - General service error  (Anything that fails during service list processing. The client will need to notify us) 

### Example response

    <?xml version="1.0" encoding="utf-8"?>
    <service_definition>
      <service_code>DMV66</service_code>	
      <attributes>
        <attribute>
          <variable>true</variable>
          <code>WHISHETN</code>
          <datatype>singlevaluelist</datatype>
          <required>true</required>
          <datatype_description></datatype_description>		
          <order>1</order>	
          <description>What is the ticket/tag/DL number?</description>
          <values>
            <value>
              <key>123</key>
              <name>Ford</name>
            </value>
            <value>
              <key>124</key>
              <name>Chrysler</name>
              <disable_message>We do not have records for Chrysler cars</disable_message>
            </value>
          </values>
        </attribute>
      </attributes>
    </service_definition>

## POST Service Request

<table class="method-table">
<tr>
<th scope="row"> Purpose </th>
<td> Create service requests </td>
</tr>
<tr>
<th scope="row"> URL </th>
<td> https://[API endpoint]/requests.[format] </td>
</tr>
<tr>
<th scope="row"> Sample URL </th>
<td>  https://api.city.gov/dev/v2/requests.xml </td>
</tr>
<tr>
<th scope="row"> Format sent </th>
<td>  Content-Type: application/x-www-form-urlencoded </td>
</tr>
<tr>
<th scope="row"> Formats returned </th>
<td>  XML (JSON available if denoted by <a href="/Service_Discovery" title="Service Discovery">Service Discovery</a>) </td>
</tr>
<tr>
<th scope="row"> HTTP Method </th>
<td> POST </td>
</tr>
<tr>
<th scope="row"> Requires API Key </th>
<td> Yes </td>
</tr>
</table>

### Required Arguments

<table class="spec-table arguments-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<td class="field">
<dl><dt>jurisdiction_id
</dt></dl>
</td>
<td> </td>
<td> <span style="color: red">This is only required if the endpoint serves multiple jurisdictions</span> </td>
</tr>
<tr>
<td class="field">
<dl><dt>service_code
</dt></dl>
</td>
<td> </td>
<td> This is obtained from <a href="#GET_Service_List">GET Service List</a> method </td>
</tr>
<tr>
<td class="field">
<dl><dt><span class="field-alternatives">location parameter</span>
</dt></dl>
</td>
<td> A full location parameter must be submitted.  </td>
<td> One of <span class="strict-value">lat</span> &amp; <span class="strict-value">long</span> or <span class="strict-value">address_string</span> or <span class="strict-value">address_id</span> </td>
</tr>
<tr>
<td class="field">
<dl><dt>attribute
</dt></dl>
</td>
<td> An array of key/value responses based on Service Definitions.  </td>
<td> This takes the form of attribute[code]=value where multiple code/value pairs can be specified as well as multiple values for the same code in the case of a multivaluelist datatype (attribute[code1][]=value1&amp;attribute[code1][]=value2&amp;attribute[code1][]=value3) - see example. <br /><span style="color:red">This is only required if the service_code requires a service definition with required fields</span>.  </td>
</tr>
</table>

### Optional Arguments

<table class="spec-table arguments-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<td class="field">
<dl><dt>lat
</dt></dl>
</td>
<td> Latitude using the <a href="https://en.wikipedia.org/wiki/World_Geodetic_System" class="external text" rel="nofollow">(WGS84)</a> projection.  </td>
<td> <span class="strict-value">lat</span> &amp; <span class="strict-value">long</span> both need to be sent even though they are sent as two separate parameters. <span class="strict-value">lat</span> &amp; <span class="strict-value">long</span> are required if no <span class="strict-value">address_string</span> or <span class="strict-value">address_id</span> is provided.  </td>
</tr>
<tr>
<td class="field">
<dl><dt>long
</dt></dl>
</td>
<td> Longitude using the <a href="https://en.wikipedia.org/wiki/World_Geodetic_System" class="external text" rel="nofollow">(WGS84)</a> projection.  </td>
<td> <span class="strict-value">lat</span> &amp; <span class="strict-value">long</span> both need to be sent even though they are sent as two separate parameters. <span class="strict-value">lat</span> &amp; <span class="strict-value">long</span> are required if no <span class="strict-value">address_string</span> or <span class="strict-value">address_id</span> is provided.  </td>
</tr>
<tr>
<td class="field">
<dl><dt>address_string
</dt></dl>
</td>
<td> Human entered address or description of location.  </td>
<td> This is required if no <span class="strict-value">lat</span>/<span class="strict-value">long</span> or <span class="strict-value">address_id</span> are provided. This should be written from most specific to most general geographic unit, eg address number or cross streets, street name, neighborhood/district, city/town/village, county, postal code.  </td>
</tr>
<tr>
<td class="field">
<dl><dt>address_id
</dt></dl>
</td>
<td> The internal address ID used by a jurisdiction's master address repository or other addressing system.  </td>
<td> This is required if no <span class="strict-value">lat</span>/<span class="strict-value">long</span> or <span class="strict-value">address_string</span> are provided.  </td>
</tr>
<tr>
<td class="field">
<dl><dt>email
</dt></dl>
</td>
<td> The email address of the person submitting the request </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt>device_id
</dt></dl>
</td>
<td> The unique device ID of the device submitting the request. This is usually only used for mobile devices.  </td>
<td> Android devices can use TelephonyManager.getDeviceId() and iPhones can use [UIDevice currentDevice].uniqueIdentifier </td>
</tr>
<tr>
<td class="field">
<dl><dt>account_id
</dt></dl>
</td>
<td> The unique ID for the user account of the person submitting the request </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt>first_name
</dt></dl>
</td>
<td> The given name of the person submitting the request </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt>last_name
</dt></dl>
</td>
<td> The family name of the person submitting the request </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt>phone
</dt></dl>
</td>
<td> The phone number of the person submitting the request </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt>description
</dt></dl>
</td>
<td> A full description of the request or report being submitted.  </td>
<td> This may contain line breaks, but not html or code. Otherwise, this is free form text limited to 4,000 characters.  </td>
</tr>
<tr>
<td class="field">
<dl><dt>media_url
</dt></dl>
</td>
<td> A URL to media associated with the request, eg an image.  </td>
<td> If the endpoint supports it, this parameter can be supplied multiple times. </td>
</tr>
</table>

### Response

<table class="spec-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">service_requests ⇊ </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">request ↴ </th>
</tr>
<tr>
<td class="field">
<dl><dt> service_request_id
</dt></dl>
</td>
<td> The unique ID of the service request created.  </td>
<td> <span style="color: red">This should not be returned if token is returned</span> </td>
</tr>
<tr>
<td class="field">
<dl><dt>  token
</dt></dl>
</td>
<td> If returned, use this to call <a href="#GET_service_request_id_from_a_token">GET service_request_id from a token</a>.  </td>
<td> <span style="color: red">This should not be returned if service_request_id is returned</span> </td>
</tr>
<tr>
<td class="field">
<dl><dt>  service_notice
</dt></dl>
</td>
<td> Information about the action expected to fulfill the request or otherwise address the information reported.  </td>
<td> May not be returned </td>
</tr>
<tr>
<td class="field">
<dl><dt>  account_id
</dt></dl>
</td>
<td> The unique ID for the user account of the person submitting the request.  </td>
<td> May not be returned </td>
</tr>
</table>

### Possible Errors

The numbers represent the HTTP status code returned for each error type:

*  404 - service_code or jurisdiction_id was not found (specified in error response)
*  400 - service_code or jurisdiction_id was not provided (specified in error response)
*  400 - General Service Error (Any failure during create request processing, eg CRM is down. Client will need to notify us) 

### Example Request

    POST /dev/v2/requests.xml
    Host: api.city.gov
    Content-Type: application/x-www-form-urlencoded; charset=utf-8

    api_key=xyz&jurisdiction_id=city.gov&service_code=001&lat=37.76524078&long=-122.4212043&address_string=1234+5th+street&email=smit333%40sfgov.edu&device_id=tt222111&account_id=123456&first_name=john&last_name=smith&phone=111111111&description=A+large+sinkhole+is+destroying+the+street&media_url=http%3A%2F%2Ffarm3.static.flickr.com%2F2002%2F2212426634_5ed477a060.jpg&attribute[WHISPAWN]=123456&attribute[WHISDORN]=COISL001

### Example response:

    <?xml version="1.0" encoding="utf-8"?>
    <service_requests>
      <request>
        <service_request_id>293944</service_request_id>
        <service_notice>
          The City will inspect and require the responsible party to correct within 24 hours and/or issue a Correction Notice or Notice of Violation of the Public Works Code
        </service_notice>
        <account_id/>
      </request>
    </service_requests>

## GET service_request_id from a token

<table class="method-table">
<tr>
<th scope="row"> Conditional </th>
<td> Yes - <span style="font-weight&nbsp;: bold; color: red">This call is only necessary if the response from <i>POST Service Request</i> contains a token</span> </td>
</tr>
<tr>
<th scope="row"> Purpose </th>
<td> Get the service_request_id from a temporary token. This is unnecessary if the response from creating a service request does not contain a token.  </td>
</tr>
<tr>
<th scope="row"> URL </th>
<td> https://[API endpoint]/tokens/[token id].[format] </td>
</tr>
<tr>
<th scope="row"> Sample URL </th>
<td>   https://api.city.gov/dev/v2/tokens/123456.xml?jurisdiction_id=city.gov </td>
</tr>
<tr>
<th scope="row"> Formats </th>
<td>  XML (JSON available if denoted by <a href="/Service_Discovery" title="Service Discovery">Service Discovery</a>) </td>
</tr>
<tr>
<th scope="row"> HTTP Method </th>
<td> GET </td>
</tr>
<tr>
<th scope="row"> Requires API Key </th>
<td> No </td>
</tr>
</table>

### Required Arguments

<table class="spec-table arguments-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<td class="field">
<dl><dt>jurisdiction_id
</dt></dl>
</td>
<td> </td>
<td> <span style="color: red">This is only required if the endpoint serves multiple jurisdictions</span> </td>
</tr>
<tr>
<td class="field">
<dl><dt><span class="field-url">token</span>
</dt></dl>
</td>
<td> </td>
<td> This is obtained from the <a href="#POST_Service_Requests">POST Service Requests</a> method </td>
</tr>
</table>

### Response

<table class="spec-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">service_requests ⇊ </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">request ↴ </th>
</tr>
<tr>
<td class="field">
<dl><dt> service_request_id
</dt></dl>
</td>
<td> The unique ID for the service request created. This can be used to call the <a href="#GET_Service_Request">GET Service Request</a> method.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> token
</dt></dl>
</td>
<td> The token ID used to make this call.  </td>
<td> </td>
</tr>
</table>

### Possible Errors

The numbers represent the HTTP status code returned for each error type:

*  404 - jurisdiction_id or token not found (specified in error response)
*  400 - jurisdiction_id or token was not provided (specified in error response)
*  400 - General Service error (Any failure during service query processing. Client will have to notify us)

### Example response

    <?xml version="1.0" encoding="utf-8"?>
    <service_requests>
      <request>
        <service_request_id>638344</service_request_id>
        <token>12345</token>
      </request>
    </service_requests>

## GET Service Requests

<table class="method-table">
<tr>
<th scope="row"> Purpose </th>
<td> Query the current status of multiple requests </td>
</tr>
<tr>
<th scope="row"> URL </th>
<td> https://[API endpoint]/requests.[format] </td>
</tr>
<tr>
<th scope="row"> Sample URL </th>
<td>   https://api.city.gov/dev/v2/requests.xml?start_date=2010-05-24T00:00:00Z&amp;end_date=2010-06-24T00:00:00Z&amp;status=open&amp;jurisdiction_id=city.gov </td>
</tr>
<tr>
<th scope="row"> Formats </th>
<td>  XML (JSON available if denoted by <a href="/Service_Discovery" title="Service Discovery">Service Discovery</a>) </td>
</tr>
<tr>
<th scope="row"> HTTP Method </th>
<td> GET </td>
</tr>
<tr>
<th scope="row"> Requires API Key </th>
<td> No </td>
</tr>
</table>

### Required Arguments

<table class="spec-table arguments-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<td class="field">
<dl><dt>jurisdiction_id
</dt></dl>
</td>
<td> </td>
<td> <span style="color: red">This is only required if the endpoint serves multiple jurisdictions</span> </td>
</tr>
</table>

### Optional Arguments

<table class="spec-table arguments-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<td class="field">
<dl><dt>service_request_id
</dt></dl>
</td>
<td> To call multiple Service Requests at once, multiple service_request_id can be declared; comma delimited.  </td>
<td> This overrides all other arguments.  </td>
</tr>
<tr>
<td class="field">
<dl><dt>service_code
</dt></dl>
</td>
<td> Specify the service type by calling the unique ID of the service_code.  </td>
<td> This defaults to all service codes when not declared; can be declared multiple times, comma delimited </td>
</tr>
<tr>
<td class="field">
<dl><dt>start_date
</dt></dl>
</td>
<td> Earliest datetime to include in search. When provided with end_date, allows one to search for requests which have a requested_datetime that matches a given range, but may not span more than 90 days.  </td>
<td> When not specified, the range defaults to most recent 90 days. Must use w3 format, eg 2010-01-01T00:00:00Z.  </td>
</tr>
<tr>
<td class="field">
<dl><dt>end_date
</dt></dl>
</td>
<td> Latest datetime to include in search. When provided with start_date, allows one to search for requests which have a requested_datetime that matches a given range, but may not span more than 90 days.  </td>
<td> When not specified, the range defaults to most recent 90 days. Must use w3 format, eg 2010-01-01T00:00:00Z.  </td>
</tr>
<tr>
<td class="field">
<dl><dt>status
</dt></dl>
</td>
<td> Allows one to search for requests which have a specific status. This defaults to all statuses; can be declared multiple times, comma delimited; </td>
<td> Options: <span class="strict-value">open</span>, <span class="strict-value">closed</span> </td>
</tr>
</table>

### Response

<table class="spec-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">service_requests ⇊ </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">request ↴ </th>
</tr>
<tr>
<td class="field">
<dl><dt> service_request_id
</dt></dl>
</td>
<td> The unique ID of the service request created.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> status
</dt></dl>
</td>
<td> The current status of the service request.  <ul><li> <span class="strict-value">open</span>: it has been reported. 
</li><li> <span class="strict-value">closed</span>: it has been resolved.
</li></ul>
</td>
<td> Options: <span class="strict-value">open</span>, <span class="strict-value">closed</span> </td>
</tr>
<tr>
<td class="field">
<dl><dt> status_notes
</dt></dl>
</td>
<td> Explanation of why status was changed to current state or more details on current status than conveyed with status alone.  </td>
<td> May not be returned </td>
</tr>
<tr>
<td class="field">
<dl><dt> service_name
</dt></dl>
</td>
<td> The human readable name of the service request type </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> service_code
</dt></dl>
</td>
<td> The unique identifier for the service request type </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> description
</dt></dl>
</td>
<td> A full description of the request or report submitted.  </td>
<td> This may contain line breaks, but not html or code. Otherwise, this is free form text limited to 4,000 characters.  </td>
</tr>
<tr>
<td class="field">
<dl><dt> agency_responsible
</dt></dl>
</td>
<td> The agency responsible for fulfilling or otherwise addressing the service request.  </td>
<td> May not be returned </td>
</tr>
<tr>
<td class="field">
<dl><dt> service_notice
</dt></dl>
</td>
<td> Information about the action expected to fulfill the request or otherwise address the information reported.  </td>
<td> May not be returned </td>
</tr>
<tr>
<td class="field">
<dl><dt> requested_datetime
</dt></dl>
</td>
<td> The date and time when the service request was made.  </td>
<td> Returned in w3 format, eg 2010-01-01T00:00:00Z </td>
</tr>
<tr>
<td class="field">
<dl><dt> updated_datetime
</dt></dl>
</td>
<td> The date and time when the service request was last modified. For requests with status=closed, this will be the date the request was closed.  </td>
<td> Returned in w3 format, eg 2010-01-01T00:00:00Z </td>
</tr>
<tr>
<td class="field">
<dl><dt> expected_datetime
</dt></dl>
</td>
<td> The date and time when the service request can be expected to be fulfilled. This may be based on a service-specific service level agreement.  </td>
<td> May not be returned </td>
</tr>
<tr>
<td class="field">
<dl><dt> address
</dt></dl>
</td>
<td> Human readable address or description of location.  </td>
<td> This should be provided from most specific to most general geographic unit, eg address number or cross streets, street name, neighborhood/district, city/town/village, county, postal code.  </td>
</tr>
<tr>
<td class="field">
<dl><dt> address_id
</dt></dl>
</td>
<td> The internal address ID used by a jurisdictions master address repository or other addressing system.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> zipcode
</dt></dl>
</td>
<td> The postal code for the location of the service request.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> lat
</dt></dl>
</td>
<td> latitude using the <a href="https://en.wikipedia.org/wiki/World_Geodetic_System" class="external text" rel="nofollow">(WGS84)</a> projection.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> long
</dt></dl>
</td>
<td> longitude using the <a href="https://en.wikipedia.org/wiki/World_Geodetic_System" class="external text" rel="nofollow">(WGS84)</a> projection.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> media_url
</dt></dl>
</td>
<td> A URL to media associated with the request, eg an image.  </td>
<td> A convention for parsing media from this URL has yet to be established, so currently it will be done on a case by case basis much like Twitter.com does. For example, if a jurisdiction accepts photos submitted via Twitpic.com, then clients can parse the page at the Twitpic URL for the image given the conventions of Twitpic.com. This could also be a URL to a media RSS feed where the clients can parse for media in a more structured way.  </td>
</tr>
</table>

### Response Volume

Default query limit is a span of 90 days or first 1000 requests returned, whichever is smallest.

### Possible Errors

The numbers represent the HTTP status code returned for each error type:

*  404 - jurisdiction_id not found (specified in error response)
*  400 - jurisdiction_id was not provided (specified in error response)
*  400 - General Service error (Any failure during service query processing. Client will have to notify us)

### Example response


    <?xml version="1.0" encoding="utf-8"?>
    <service_requests>
      <request>
        <service_request_id>638344</service_request_id>
        <status>closed</status>
        <status_notes>Duplicate request.</status_notes>
        <service_name>Sidewalk and Curb Issues</service_name>
        <service_code>006</service_code>
        <description></description>
        <agency_responsible></agency_responsible>
        <service_notice></service_notice>
        <requested_datetime>2010-04-14T06:37:38-08:00</requested_datetime>
        <updated_datetime>2010-04-14T06:37:38-08:00</updated_datetime>
        <expected_datetime>2010-04-15T06:37:38-08:00</expected_datetime>
        <address>8TH AVE and JUDAH ST</address>
        <address_id>545483</address_id>
        <zipcode>94122</zipcode>
        <lat>37.762221815</lat>
        <long>-122.4651145</long>
        <media_url>https://city.gov.s3.example.com/requests/media/638344.jpg </media_url>
      </request>
      <request>
        <service_request_id>638349</service_request_id>
        <status>open</status>
        <status_notes></status_notes>
        <service_name>Sidewalk and Curb Issues</service_name>
        <service_code>006</service_code>
        <description></description>
        <agency_responsible></agency_responsible>
        <service_notice></service_notice>
        <requested_datetime>2010-04-19T06:37:38-08:00</requested_datetime>
        <updated_datetime>2010-04-19T06:37:38-08:00</updated_datetime>
        <expected_datetime>2010-04-19T06:37:38-08:00</expected_datetime>
        <address>8TH AVE and JUDAH ST</address>
        <address_id>545483</address_id>
        <zipcode>94122</zipcode>
        <lat>37.762221815</lat>
        <long>-122.4651145</long>
        <media_url>https://city.gov.s3.example.com/requests/media/638349.jpg </media_url>
      </request>
    </service_requests>

## GET Service Request

<table class="method-table">
<tr>
<th scope="row"> Purpose </th>
<td> Query the current status of an individual request </td>
</tr>
<tr>
<th scope="row"> URL </th>
<td> https://[API endpoint]/requests/[service_request_id].[format] </td>
</tr>
<tr>
<th scope="row"> Sample URL </th>
<td>   https://api.city.gov/dev/v2/requests/123456.xml?jurisdiction_id=city.gov </td>
</tr>
<tr>
<th scope="row"> Formats </th>
<td>  XML (JSON available if denoted by <a href="/Service_Discovery" title="Service Discovery">Service Discovery</a>) </td>
</tr>
<tr>
<th scope="row"> HTTP Method </th>
<td> GET </td>
</tr>
<tr>
<th scope="row"> Requires API Key </th>
<td> No </td>
</tr>
</table>

### Required Arguments

<table class="spec-table arguments-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<td class="field">
<dl><dt>jurisdiction_id
</dt></dl>
</td>
<td> </td>
<td> <span style="color: red">This is only required if the endpoint serves multiple jurisdictions</span> </td>
</tr>
<tr>
<td class="field">
<dl><dt><span class="field-url">service_request_id</span>
</dt></dl>
</td>
<td> </td>
<td> The service_request_id is specified in the main URL path rather than an added query string parameter.  </td>
</tr>
</table>

### Optional Arguments

None

### Response

<table class="spec-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">service_requests ⇊ </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">request ↴ </th>
</tr>
<tr>
<td class="field">
<dl><dt> service_request_id
</dt></dl>
</td>
<td> The unique ID of the service request created.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> status
</dt></dl>
</td>
<td> The current status of the service request.  <ul><li> <span class="strict-value">open</span>: it has been reported. 
</li><li> <span class="strict-value">closed</span>: it has been resolved.
</li></ul>
</td>
<td> Options: <span class="strict-value">open</span>, <span class="strict-value">closed</span> </td>
</tr>
<tr>
<td class="field">
<dl><dt> status_notes
</dt></dl>
</td>
<td> Explanation of why status was changed to current state or more details on current status than conveyed with status alone.  </td>
<td> May not be returned </td>
</tr>
<tr>
<td class="field">
<dl><dt> service_name
</dt></dl>
</td>
<td> The human readable name of the service request type </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> service_code
</dt></dl>
</td>
<td> The unique identifier for the service request type </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> description
</dt></dl>
</td>
<td> A full description of the request or report submitted.  </td>
<td> This may contain line breaks, but not html or code. Otherwise, this is free form text limited to 4,000 characters.  </td>
</tr>
<tr>
<td class="field">
<dl><dt> agency_responsible
</dt></dl>
</td>
<td> The agency responsible for fulfilling or otherwise addressing the service request.  </td>
<td> May not be returned </td>
</tr>
<tr>
<td class="field">
<dl><dt> service_notice
</dt></dl>
</td>
<td> Information about the action expected to fulfill the request or otherwise address the information reported.  </td>
<td> May not be returned </td>
</tr>
<tr>
<td class="field">
<dl><dt> requested_datetime
</dt></dl>
</td>
<td> The date and time when the service request was made.  </td>
<td> Returned in w3 format, eg 2010-01-01T00:00:00Z </td>
</tr>
<tr>
<td class="field">
<dl><dt> updated_datetime
</dt></dl>
</td>
<td> The date and time when the service request was last modified. For requests with status=closed, this will be the date the request was closed.  </td>
<td> Returned in w3 format, eg 2010-01-01T00:00:00Z </td>
</tr>
<tr>
<td class="field">
<dl><dt> expected_datetime
</dt></dl>
</td>
<td> The date and time when the service request can be expected to be fulfilled. This may be based on a service-specific service level agreement.  </td>
<td> May not be returned </td>
</tr>
<tr>
<td class="field">
<dl><dt> address
</dt></dl>
</td>
<td> Human readable address or description of location.  </td>
<td> This should be provided from most specific to most general geographic unit, eg address number or cross streets, street name, neighborhood/district, city/town/village, county, postal code.  </td>
</tr>
<tr>
<td class="field">
<dl><dt> address_id
</dt></dl>
</td>
<td> The internal address ID used by a jurisdictions master address repository or other addressing system.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> zipcode
</dt></dl>
</td>
<td> The postal code for the location of the service request.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> lat
</dt></dl>
</td>
<td> latitude using the <a href="https://en.wikipedia.org/wiki/World_Geodetic_System" class="external text" rel="nofollow">(WGS84)</a> projection.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> long
</dt></dl>
</td>
<td> longitude using the <a href="https://en.wikipedia.org/wiki/World_Geodetic_System" class="external text" rel="nofollow">(WGS84)</a> projection.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> media_url
</dt></dl>
</td>
<td> A URL to media associated with the request, eg an image.  </td>
<td> A convention for parsing media from this URL has yet to be established, so currently it will be done on a case by case basis much like Twitter.com does. For example, if a jurisdiction accepts photos submitted via Twitpic.com, then clients can parse the page at the Twitpic URL for the image given the conventions of Twitpic.com. This could also be a URL to a media RSS feed where the clients can parse for media in a more structured way.  </td>
</tr>
</table>

### Possible Errors

The numbers represent the HTTP status code returned for each error type:

*  404 - jurisdiction_id not found (specified in error response)
*  400 - jurisdiction_id was not provided (specified in error response)
*  400 - General Service error (Any failure during service query processing. Client will have to notify us)

### Example response

    <?xml version="1.0" encoding="utf-8"?>
    <service_requests>
      <request>
        <service_request_id>638344</service_request_id>
        <status>closed</status>
        <status_notes>Duplicate request.</status_notes>
        <service_name>Sidewalk and Curb Issues</service_name>
        <service_code>006</service_code>
        <description></description>
        <agency_responsible></agency_responsible>
        <service_notice></service_notice>
        <requested_datetime>2010-04-14T06:37:38-08:00</requested_datetime>
        <updated_datetime>2010-04-14T06:37:38-08:00</updated_datetime>
        <expected_datetime>2010-04-15T06:37:38-08:00</expected_datetime>
        <address>8TH AVE and JUDAH ST</address>
        <address_id>545483</address_id>
        <zipcode>94122</zipcode>
        <lat>37.762221815</lat>
        <long>-122.4651145</long>
        <media_url>https://city.gov.s3.example.com/requests/media/638344.jpg </media_url>
      </request>
    </service_requests>


## GET Service Request Updates

<table class="method-table">
<tr>
<th scope="row"> Purpose
</th><td> Fetch a list of recent updates to Requests
</td></tr>
<tr>
<th scope="row">URL</th>
<td> https://[API endpoint]/servicerequestupdates.[format]</td>
</tr>
<tr>
<th scope="row">Sample URL</th>
<td>https://api.city.example.com/dev/v2.1/servicerequestupdates?start_date=2010-05-24T00:00:00Z&amp;end_date=2010-06-24T00:00:00Z&amp;jurisdiction_id=city.gov</td>
</tr>
<tr>
<th scope="row">Formats</th>
<td>XML (JSON available if denoted by <a href="https://wiki.open311.org/Service_Discovery" title="Service Discovery">Service Discovery</a>)</td>
</tr>
<tr>
<th scope="row">HTTP Method</th>
<td>GET
</td>
</tr>
<tr>
<th scope="row">Requires API Key</th>
<td>No</td>
</tr>
</table>

### Required arguments

<table class="spec-table arguments-table">
<tr>
<th>Field Name</th>
<th class="spec-description">Description</th>
<th class="spec-requirements"> Notes &amp; Requirements</th>
</tr>
<tr>
<td class="field"><dl><dt>jurisdiction_id</dt></dl></td>
<td></td>
<td><span style="color: red">This is only required if the endpoint serves multiple jurisdictions</span></td>
</tr>
</table>

### Optional arguments

<table class="spec-table arguments-table">
<tr>
<th>Field Name</th>
<th class="spec-description">Description</th>
<th class="spec-requirements"> Notes &amp; Requirements</th>
</tr>
<tr>
<td class="field"><dl><dt>start_date</dt></dl></td>
<td>Earliest update to include in returned results</td>
<td>In W3 format</td>
</tr>
<tr>
<td class="field"><dl><dt>end_date</dt></dl></td>
<td>Latest update to include in returned results</td>
<td>In W3 format</td>
</tr>
</table>

### Response

<table class="spec-table">
<tr>
<th>Field Name</th>
<th class="spec-description">Description</th>
<th class="spec-requirements"> Notes &amp; Requirements</th>
</tr>
<tr>
<th colspan="3" align="left" class="response-container" align="left">service_request_updates ⇊</th>
</tr>
<tr>
<th colspan="3" align="left" class="response-container" align="left">request_update ↴</th>
</tr>
<tr>
<td class="field"><dl><dt> update_id</dt></dl></td>
<td>The ID of the service request update.</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt> service_request_id</dt></dl></td>
<td>The ID of the service request that the update is for.</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt> status</dt></dl></td>
<td>The status of the service request after the update.</td>
<td>Possible values: OPEN, CLOSED</td>
</tr>
<tr>
<td class="field"><dl><dt>updated_datetime</dt></dl></td>
<td>The datetime of the update.</td>
<td>In W3 format</td>
</tr>
<tr>
<td class="field"><dl><dt>description</dt></dl></td>
<td>The text of the update.</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt>media_url</dt></dl></td>
<td>The URL of any associated media, e.g an image</td>
<td></td>
</tr>
</table>

### Response Volume

The default query limit is a span of 24 hours or the first thousand requests, whichever is smallest.

### Possible Errors

The numbers represent the HTTP status code returned for each error type:

* 404 - jurisdiction_id not found
* 400 - jurisdiction_id was not provided
* 400 - General service error

### Example response

    <?xml version="1.0" encoding="utf-8"?>
    <service_request_updates>
        <request_update>
            <update_id>20474</update_id>
            <service_request_id>2934</service_request_id>
            <status>OPEN</status>
            <updated_datetime>2010-04-14T10:37:38-01:00</updated_datetime>
            <description>This problem has been scheduled for inspection</description>
        </request_update>
        <request_update>
            <update_id>20473</update_id>
            <service_request_id>2937</service_request_id>
            <status>OPEN</status>
            <updated_datetime>2010-04-14T10:23:54-01:00</updated_datetime>
            <description>An engineering team will be starting work shortly</description>
        </request_update>
        <request_update>
            <update_id>20472</update_id>
            <service_request_id>2930</service_request_id>
            <status>CLOSED</status>
            <updated_datetime>2010-04-14T10:07:45-01:00</updated_datetime>
            <description>This pothole has been repaired.</description>
        </request_update>
        <request_update>
            <update_id>20471</update_id>
            <service_request_id>2934</service_request_id>
            <status>OPEN</status>
            <updated_datetime>2010-04-14T09:52:21-01:00</updated_datetime>
            <description>Awaiting shceduling of inspection team.</description>
        </request_update>
    </service_request_updates>


## POST Service Request Update

<table class="method-table">
<tr>
<th scope="row"> Purpose </th>
<td>Post an update to a service request</td>
</tr>
<tr>
<th scope="row">URL</th>
<td> https://[API endpoint]/servicerequestupdates.[format]</td>
</tr>
<tr>
<th scope="row">Sample URL</th>
<td>https://api.city.gov/dev/v2/servicerequestupdates.xml</td>
</tr>
<tr>
<th scope="row">Formats</th>
<td>XML (JSON available if denoted by <a href="https://wiki.open311.org/Service_Discovery" title="Service Discovery">Service Discovery</a>)</td>
</tr>
<tr>
<th scope="row">HTTP Method</th>
<td>POST</td>
</tr>
<tr>
<th scope="row">Requires API Key</th>
<td>Yes</td>
</tr>
</table>

### Required Parameters

<table class="spec-table arguments-table">
<tr>
<th>Field Name</th>
<th class="spec-description">Description</th>
<th class="spec-requirements"> Notes &amp; Requirements</th>
</tr>
<tr>
<td class="field"><dl><dt>jurisdiction_id</dt></dl></td>
<td></td>
<td><span style="color: red">This is only required if the endpoint serves multiple jurisdictions</span></td>
</tr>
<tr>
<td class="field"><dl><dt>update_id</dt></dl></td>
<td>The id of the update</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt>service_request_id</dt></dl></td>
<td>The ID of the service request the update is for</td>
<td>This should be the service_request_id returned from a previous POST ServiceRequest call</td>
</tr>
<tr>
<td class="field"><dl><dt>updated_datetime</dt></dl></td>
<td>The date and time of the update</td>
<td>In W3 format</td>
</tr>
<tr>
<td class="field"><dl><dt>status</dt></dl></td>
<td>The status of the service request after the update</td>
<td>Possible values: OPEN or CLOSED</td>
</tr>
<tr>
<td class="field"><dl><dt>description</dt></dl></td>
<td>The message associated with the update</td>
<td></td>
</tr>
</table>

### Optional Parameters

<table class="spec-table arguments-table">
<tr>
<th>Field Name</th>
<th class="spec-description">Description</th>
<th class="spec-requirements"> Notes &amp; Requirements</th>
</tr>
<tr>
<td class="field"><dl><dt>email</dt></dl></td>
<td> The email address of the person submitting the update</td>
<td> </td>
</tr>
<tr>
<td class="field"><dl><dt>phone</dt></dl></td>
<td> The phone number of the person submitting the update</td>
<td> </td>
</tr>
<tr>
<td class="field"><dl><dt>last_name</dt></dl></td>
<td>The last name of the person leaving the update</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt>first_name</dt></dl></td>
<td>The first name of the person leaving the update</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt>title</dt></dl></td>
<td>The title of the person leaving the report</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt>media_url</dt></dl></td>
<td>The URL of any associated media, e.g a photograph</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt>account_id</dt></dl></td>
<td>The unique ID for the user account of the person submitting the update</td>
<td></td>
</tr>
</table>

### Response

<table class="spec-table">
<tr>
<th>Field Name</th>
<th class="spec-description">Description</th>
<th class="spec-requirements"> Notes &amp; Requirements</th>
</tr>
<tr>
<th colspan="3" align="left" class="response-container" align="left">service_request_updates ⇊</th>
</tr>
<tr>
<th colspan="3" align="left" class="response-container" align="left">request_update ↴</th>
</tr>
<tr>
<td class="field"><dl><dt>update_id</dt></dl></td>
<td>The ID of the service request update.</td>
<td>This should not be returned if token is returned</td>
</tr>
<tr>
<td class="field"><dl><dt>token</dt></dl></td>
<td>If returned use this to call GET update_id from a token.</td>
<td>This should not be returned if service_request_id is returned</td>
</tr>
<tr>
<td class="field"><dl><dt>account_id</dt></dl></td>
<td>The unique ID for the user account of the person submitting the request</td>
<td>May not be returned</td>
</tr>
</table>

### Possible Errors

The numbers represent the HTTP status code returned for each error type:

* 404 - jurisdiction_id or service_request_id not found (specified in error message)
* 400 - Required argument was not provided (specified in error message)
* 400 - General service error

### Example Request

    POST /v2.1/servicerequestupdates.xml
    HOST api.city.gov
    Content-Tpe: application/x-www-form-urlencoded; charset=utf-8

    api_key=xyz&jurisdiction_id=city.gov&update_id=13456&service_request_id=1934&status=OPEN&description=The+pothole+has+got+much+larger&updated_datetime=2010-04-14T10:33:11-01:00&email=user%40example.com&last_name=User&first_name=A

### Example Response

    <?xml version="1.0" encoding="utf-8"?>
    <service_request_updates>
        <request_update>
            <update_id>392732</update_id>
        </request_update>
    </service_request_updates>

## GET update_id from a token

<table class="method-table">
<tr>
<th scope="row"> Conditional</th>
<td> Yes - <span style="font-weight&nbsp;: bold; color: red">This call is only necessary if the response from <i>POST Service Request Update</i> contains a token</span></td>
</tr>
<tr>
<th scope="row">Purpose</th>
<td> Get the update_id from a temporary token. This is unnecessary if the response from creating a service request update does not contain a token.</td>
</tr>
<tr>
<th scope="row">URL</th>
<td>https://[API endpoint]/update_tokens/[token id].[format]</td>
</tr>
<tr>
<th scope="row">Sample URL</th>
<td>https://api.city.gov/dev/v2.1/update_tokens/123456.xml?jurisdiction_id=city.gov</td>
</tr>
<tr>
<th scope="row">Formats</th>
<td>XML (JSON available if denoted by <a href="/Service_Discovery" title="Service Discovery">Service Discovery</a>)</td>
</tr>
<tr>
<th scope="row">HTTP Method</th>
<td>GET</td>
</tr>
<tr>
<th scope="row">Requires API Key</th>
<td>No</td>
</tr>
</table>

### Required arguments

<table class="spec-table arguments-table">
<tr>
<th>Field Name</th>
<th class="spec-description">Description</th>
<th class="spec-requirements"> Notes &amp; Requirements</th>
</tr>
<tr>
<td class="field"><dl><dt>jurisdiction_id</dt></dl></td>
<td></td>
<td><span style="color: red">This is only required if the endpoint serves multiple jurisdictions</span></td>
</tr>
<td class="field"><dl><dt>token</dt></dl></td>
<td></td>
<td>This is obtained from the POST Service Request Update method</td>
</tr>
</table>

### Response

<table class="spec-table">
<tr>
<th>Field Name</th>
<th class="spec-description">Description</th>
<th class="spec-requirements"> Notes &amp; Requirements</th>
</tr>
<tr>
<th colspan="3" align="left" class="response-container" align="left">service_request_updates ⇊</th>
</tr>
<tr>
<th colspan="3" align="left" class="response-container" align="left">request_update ↴</th>
</tr>
<tr>
<td class="field"><dl><dt>update_id</dt></dl></td>
<td>The ID of the service request update.</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt>token</dt></dl></td>
<td>The token used to make this call</td>
<td></td>
</tr>

### Possible Errors

The numbers represent the HTTP status code returned for each error type:

* 404 - jurisdiction_id or token not found (specified in error message)
* 400 - jurisdiction_id or token was not provided (specified in error message)
* 400 - General service error

### Example Response

    <?xml version="1.0" encoding="utf-8"?>
    <service_request_updates>
        <request_update>
            <update_id>392732</update_id>
            <token>10393383</update_id>
        </request_update>
    </service_request_updates>

## Errors

### Response

<table class="spec-table">
<tr>
<th> Field Name </th>
<th class="spec-description">Description </th>
<th class="spec-requirements"> Notes &amp; Requirements </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">errors ⇊ </th>
</tr>
<tr>
<th colspan="3" class="response-container" align="left">error ↴ </th>
</tr>
<tr>
<td class="field">
<dl><dt> code
</dt></dl>
</td>
<td> The error code representing the type of error. In most cases, this should match the HTTP status code returned in the HTTP header.  </td>
<td> </td>
</tr>
<tr>
<td class="field">
<dl><dt> description
</dt></dl>
</td>
<td> A human readable description of the error that occurred. This is meant to be seen by the user.  </td>
<td> </td>
</tr>
</table>

### Errors
*  403 - Missing or Invalid API Key (specify in error message)
*  400 - The URL request is invalid  or open311 service is not running or reachable. Client should notify us after checking URL 

HTTP error codes are required, but the code in the response body shouldn't necessarily match the HTTP error code, so that more specific and unique error code identifiers can be used. The HTTP error codes should always be 404 for resources that don't exist, 403 for errors because of wrong or missing api_key and basically 400 for any other error where the request can not be fulfilled as expected. Multiple errors codes and descriptions can be returned in the body (the response is an array).

Example:

    HTTP/1.1 403 Forbidden 

    <?xml version="1.0" encoding="utf-8"?>
    <errors>
      <error>
        <code>403</code>
        <description>Invalid api_key received -- can't proceed with create_request.</description>
      </error>
    </errors>
