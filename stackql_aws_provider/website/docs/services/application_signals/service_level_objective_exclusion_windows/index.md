--- 
title: service_level_objective_exclusion_windows
hide_title: false
hide_table_of_contents: false
keywords:
  - service_level_objective_exclusion_windows
  - application_signals
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the service_level_objective_exclusion_windows resource in the aws application_signals service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>service_level_objective_exclusion_windows</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="service_level_objective_exclusion_windows" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.application_signals.service_level_objective_exclusion_windows" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_service_level_objective_exclusion_windows"
    values={[
        { label: 'list_service_level_objective_exclusion_windows', value: 'list_service_level_objective_exclusion_windows' }
    ]}
>
<TabItem value="list_service_level_objective_exclusion_windows">

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="reason" /></td>
    <td><code>string</code></td>
    <td>A description explaining why this time period should be excluded from SLO calculations.</td>
</tr>
<tr>
    <td><CopyableCode code="recurrence_rule" /></td>
    <td><code>object</code></td>
    <td>The recurrence rule for the SLO time window exclusion. Supports both cron and rate expressions.</td>
</tr>
<tr>
    <td><CopyableCode code="start_time" /></td>
    <td><code>string (date-time)</code></td>
    <td>The start of the SLO time window exclusion. Defaults to current time if not specified.</td>
</tr>
<tr>
    <td><CopyableCode code="window" /></td>
    <td><code>object</code></td>
    <td>The SLO time window exclusion .</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#list_service_level_objective_exclusion_windows"><CopyableCode code="list_service_level_objective_exclusion_windows" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-MaxResults"><code>MaxResults</code></a>, <a href="#parameter-NextToken"><code>NextToken</code></a></td>
    <td>Retrieves all exclusion windows configured for a specific SLO.</td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The ID of the SLO to list exclusion windows for.</td>
</tr>
<tr id="parameter-region">
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>AWS region (default: us-east-1)</td>
</tr>
<tr id="parameter-MaxResults">
    <td><CopyableCode code="MaxResults" /></td>
    <td><code>integer</code></td>
    <td>The maximum number of results to return in one operation. If you omit this parameter, the default of 50 is used.</td>
</tr>
<tr id="parameter-NextToken">
    <td><CopyableCode code="NextToken" /></td>
    <td><code>string</code></td>
    <td>Include this value, if it was returned by the previous operation, to get the next set of service level objectives.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_service_level_objective_exclusion_windows"
    values={[
        { label: 'list_service_level_objective_exclusion_windows', value: 'list_service_level_objective_exclusion_windows' }
    ]}
>
<TabItem value="list_service_level_objective_exclusion_windows">

Retrieves all exclusion windows configured for a specific SLO.

```sql
SELECT
reason,
recurrence_rule,
start_time,
window
FROM aws.application_signals.service_level_objective_exclusion_windows
WHERE id = '{{ id }}' -- required
AND region = '{{ region }}' -- required
AND MaxResults = '{{ MaxResults }}'
AND NextToken = '{{ NextToken }}'
;
```
</TabItem>
</Tabs>
