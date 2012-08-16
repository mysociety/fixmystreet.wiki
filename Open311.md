
**NB**: this page is currently a work in progress.

There will be a blog post along short to explain the full context for this but the brief version is that while Open311 does a lot of the things that FixMyStreet requires it's lacking in a few places. This is a proposal to fill those holes.

This details two additional methods to be added to [Open311](http://wiki.open311.org/GeoReport_v2): 
* GET Service Request Updates
* POST Service Request Update

# Get Service Request Updates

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
<td>https://api.city.gov/dev/v2/servicerequestupdates?start_date=2010-05-24T00:00:00Z&amp;end_date=2010-06-24T00:00:00Z&amp;status=open&amp;jurisdiction_id=city.gov</td>
</tr>
<tr>
<th scope="row">Formats</th>
<td>XML (JSON available if denoted by <a href="/Service_Discovery" title="Service Discovery">Service Discovery</a>)</td>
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

None

### Response

<table class="spec-table">
<tr>
<th>Field Name</th>
<th class="spec-description">Description</th>
<th class="spec-requirements"> Notes &amp; Requirements</th>
</tr>
<tr>
<th colspan="3" class="response-container">service_request_updates ⇊</th>
</tr>
<tr>
<th colspan="3" class="response-container">request_update ↴</th>
</tr>
<tr>
<td class="field"><dl><dt> update_id</dt></dl></td>
<td>The ID of the service request update.</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt> service_request_id</dt></dl></td>
<td> The ID of the service request that the update is for.</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt> status</dt></dl></td>
<td>The status of the service request after the update.</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt> updated_datetime</dt></dl></td>
<td> The datetime of the update.</td>
<td></td>
</tr>
<tr>
<td class="field"><dl><dt> description</dt></dl></td>
<td>The text of the update.</td>
<td></td>
</tr>
</table>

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
<td>XML (JSON available if denoted by <a href="/Service_Discovery" title="Service Discovery">Service Discovery</a>)</td>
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

### Required Arguments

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
<td class="field"><dl><dt>service_request_id</dt></dl></td>
<td></td>
<td>The id of the service request the update is for</td>
</tr>
<tr>
<td class="field"><dl><dt>update_id</dt></dl></td>
<td></td>
<td>The id of the update</td>
</tr>
<tr>
<td class="field"><dl><dt>updated_datetime</dt></dl></td>
<td></td>
<td>The date and time of the update</td>
</tr>
<tr>
<td class="field"><dl><dt>status</dt></dl></td>
<td></td>
<td>The status of the service request after the update</td>
</tr>
<tr>
<td class="field"><dl><dt>description</dt></dl></td>
<td></td>
<td>The message associated with the update</td>
</tr>
<tr>
<td class="field"><dl><dt>email</dt></dl></td>
<td></td>
<td>The email address of the person making the update</td>
</tr>
<tr>
<td class="field"><dl><dt>last_name</dt></dl></td>
<td></td>
<td>The last name of the person leaving the update</td>
</tr>
<tr>
<td class="field"><dl><dt>first_name</dt></dl></td>
<td></td>
<td>The first name of the person leaving the update</td>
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
<th colspan="3" class="response-container">service_request_updates ⇊</th>
</tr>
<tr>
<th colspan="3" class="response-container">request_update ↴</th>
</tr>
<tr>
<td class="field"><dl><dt> update_id</dt></dl></td>
<td>The ID of the service request update.</td>
<td></td>
</tr>
<table>
