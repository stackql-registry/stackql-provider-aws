--- 
title: delete_events_by_event_type_status
hide_title: false
hide_table_of_contents: false
keywords:
  - delete_events_by_event_type_status
  - frauddetector
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the delete_events_by_event_type_status resource in the aws frauddetector service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>delete_events_by_event_type_status</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="delete_events_by_event_type_status" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.frauddetector.delete_events_by_event_type_status" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_delete_events_by_event_type_status"
    values={[
        { label: 'get_delete_events_by_event_type_status', value: 'get_delete_events_by_event_type_status' }
    ]}
>
<TabItem value="get_delete_events_by_event_type_status">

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
    <td><CopyableCode code="event_type_name" /></td>
    <td><code>string</code></td>
    <td>The event type name. (pattern: &lt;code&gt;^&#91;0-9a-z_-&#93;+$&lt;/code&gt;)</td>
</tr>
<tr>
    <td><CopyableCode code="events_deletion_status" /></td>
    <td><code>string</code></td>
    <td>The deletion status. (IN_PROGRESS_INITIALIZING, IN_PROGRESS, CANCEL_IN_PROGRESS, CANCELED, COMPLETE, FAILED)</td>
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
    <td><a href="#get_delete_events_by_event_type_status"><CopyableCode code="get_delete_events_by_event_type_status" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Retrieves the status of a DeleteEventsByEventType action.</td>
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
<tr id="parameter-region">
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>AWS region (default: us-east-1)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_delete_events_by_event_type_status"
    values={[
        { label: 'get_delete_events_by_event_type_status', value: 'get_delete_events_by_event_type_status' }
    ]}
>
<TabItem value="get_delete_events_by_event_type_status">

Retrieves the status of a DeleteEventsByEventType action.

```sql
SELECT
event_type_name,
events_deletion_status
FROM aws.frauddetector.delete_events_by_event_type_status
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
