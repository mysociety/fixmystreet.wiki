
**NB**: this page is currently a work in progress.

There will be a blog post along short to explain the full context for this but the brief version is that while Open311 does a lot of the things that FixMyStreet requires it's lacking in a few places. This is a proposal to fill those holes.

This details two additional methods to be added to [Open311](http://wiki.open311.org/GeoReport_v2): 
* GET Service Request Updates
* POST Service Request Update

It also adds the stricture that all POSTs should be over HTTPS.

# Get Service Request Updates

<table class="method-table">
<tr>
<th scope="row"> Purpose
</th><td> Fetch a list of recent updates to Requests
</td></tr>
<tr>
<th scope="row">URL</th>
<td> http://[API endpoint]/servicerequestupdates.[format]</td>
</tr>
<tr>
<th scope="row">Sample URL</th>
<td>http://api.city.gov/dev/v2/servicerequestupdates?start_date=2010-05-24T00:00:00Z&amp;end_date=2010-06-24T00:00:00Z&amp;jurisdiction_id=city.gov</td>
</tr>
<tr>
<th scope="row">Formats</th>
<td>XML (JSON available if denoted by <a href="http://wiki.open311.org/Service_Discovery" title="Service Discovery">Service Discovery</a>)</td>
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
<th colspan="3" align="left" class="response-container">service_request_updates ⇊</th>
</tr>
<tr>
<th colspan="3" align="left" class="response-container">request_update ↴</th>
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
<td> https://[API endpoint]/servicerequestupdate.[format]</td>
</tr>
<tr>
<th scope="row">Sample URL</th>
<td>https://api.city.gov/dev/v2/servicerequestupdate.xml</td>
</tr>
<tr>
<th scope="row">Formats</th>
<td>XML (JSON available if denoted by <a href="http://wiki.open311.org/Service_Discovery" title="Service Discovery">Service Discovery</a>)</td>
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
<tr>
<td class="field"><dl><dt>email</dt></dl></td>
<td>The email address of the person making the update</td>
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
<th colspan="3" align="left" class="response-container">service_request_updates ⇊</th>
</tr>
<tr>
<th colspan="3" align="left" class="response-container">request_update ↴</th>
</tr>
<tr>
<td class="field"><dl><dt>update_id</dt></dl></td>
<td>The ID of the service request update.</td>
<td></td>
</tr>
<table>

### Possible Errors

The numbers represent the HTTP status code returned for each error type:

* 404 - jurisdiction_id not found ( specify in error message )
* 404 - service_request_id not found ( specify in error message )
* 400 - jurisdiction_id was not provided
* 400 - General service error

### Example Request

    POST /v2.1/servicerequestupdates.xml
    HOST api.city.gov
    Content-Tpe: application/x-www-form-urlencoded; charset=utf-8

    api_key=xyz&jurisdiction_id=city.gov&update_id=13456&service_request_id=1934&status=OPEN&description=The+pothole+has+got+much+larger&updated_datetime=2010-04-14T10:33:11-01:00&email=user%40example.com&last_name=User&first_name=A

### Example Reponse

    <?xml version="1.0" encoding="utf-8"?>
    <service_request_updates>
        <request_update>
            <update_id>392732</update_id>
        </request_update>
    </service_request_updates>
