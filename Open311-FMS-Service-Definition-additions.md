## Special keywords

If `private` is included in the keywords of a particular service returned by the GET Service List call, then it will be marked as `non_public` on FixMyStreet, which means reports made in that category will be automatically hidden from anyone except the reporter and staff.

## `groups`

FixMyStreet can also handle an Open311 service that, for a GET Service List call response, includes multiple groups for a particular service by looking for a `groups` element containing one or more `group` elements.

## `automated`

FixMyStreet can handle an additional optional field to any `attribute` returned by a GET Service Definition call.
This additional field can be either blank, or set to `server_set` or `hidden_field`.

If set to `hidden_field`, then the attribute will be output on the FixMyStreet website during the reporting process as a hidden input field with no label, rather than a visible one as is the default. This is meant for attributes where the expectation is that it might be filled in automatically with e.g. a selected asset or nearest road identifier.

If set to `server_set`, then the attribute is not output on the FixMyStreet website during the reporting process at all. This is meant for attributes where the Open311 sending process will automatically fill in the required information. Default processing exists for attributes with codes as follows:

<table class="spec-table">
<tr><th>Code</th><th class="spec-requirements">Description</th></tr>
<tr><td class="field">easting</td><td>The report's easting co-ordinate</td></tr>
<tr><td class="field">northing</td><td>The report's northing co-ordinate</td></tr>
<tr><td class="field">fixmystreet_id</td><td>The report's FixMyStreet ID</td></tr>
</table>

Other fields can be added with custom processing; examples include the report title/description (if those are required separately; by default Open311 puts them together in one field), or the report's URL.