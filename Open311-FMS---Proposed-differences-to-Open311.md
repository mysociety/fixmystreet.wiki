Open311 does a lot of the things that FixMyStreet requires but it's lacking in a few places. This is a proposal to fill those holes.

This page should be read in conjunction with the [Open311 specification](https://wiki.open311.org/GeoReport_v2).

The changes to Open311 in this document and wiki are as follows:

* All POSTs should be over HTTPS
* Add a GET Service Request Updates
* Add a POST Service Request Update
* [Additional states](Open311-FMS-Additional-states)
* [Additional fields on service list and definitions](Open311-FMS-Service-Definition-additions)

# POSTs over HTTPS

Because the POST requests usually pass at least some sensitive user
details such as email address of phone number these should use HTTPS in
order to protect users data.

This means that the following methods should now always use HTTPS:

* POST Service Request
* POST Service Request Updates

This is not required for GET requests as it is assumed that the
information contained in those is public information.

# Get Service Request Updates

FixMyStreet can also receive updates POSTed to it; the same format as would be returned below, posted as if we were the Open311 server receiving an update.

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
<td>Possible values: OPEN, CLOSED
(though see [[our extension|Open311-FMS-Additional-states]])</td>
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
<td>Possible values: OPEN or CLOSED
(though see [[our extension|Open311-FMS-Additional-states]])</td>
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
<td>The email address of the person leaving the update</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt>phone</dt></dl></td>
<td>The phone number of the person leaving the update</td>
<td></td>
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

One user of this extension is slightly custom: It uses `update_id_ext` for the update ID,
and adds `service_request_id_ext` (this end's report ID), `public_anonymity_required`
(did the user ask for anonymity), and `email_alerts_requested` (did they ask to be alerted).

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

### GET update_id from a token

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