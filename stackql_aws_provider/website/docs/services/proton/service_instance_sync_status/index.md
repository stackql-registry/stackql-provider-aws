--- 
title: service_instance_sync_status
hide_title: false
hide_table_of_contents: false
keywords:
  - service_instance_sync_status
  - proton
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the service_instance_sync_status resource in the aws proton service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>service_instance_sync_status</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="service_instance_sync_status" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.proton.service_instance_sync_status" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_service_instance_sync_status"
    values={[
        { label: 'get_service_instance_sync_status', value: 'get_service_instance_sync_status' }
    ]}
>
<TabItem value="get_service_instance_sync_status">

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
    <td><CopyableCode code="desired_state" /></td>
    <td><code>object</code></td>
    <td>The service instance sync desired state that's returned by Proton</td>
</tr>
<tr>
    <td><CopyableCode code="latest_successful_sync" /></td>
    <td><code>object</code></td>
    <td>The detailed data of the latest successful sync with the service instance.</td>
</tr>
<tr>
    <td><CopyableCode code="latest_sync" /></td>
    <td><code>object</code></td>
    <td>The detailed data of the latest sync with the service instance.</td>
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
    <td><a href="#get_service_instance_sync_status"><CopyableCode code="get_service_instance_sync_status" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Get the status of the synced service instance.</td>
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
    defaultValue="get_service_instance_sync_status"
    values={[
        { label: 'get_service_instance_sync_status', value: 'get_service_instance_sync_status' }
    ]}
>
<TabItem value="get_service_instance_sync_status">

Get the status of the synced service instance.

```sql
SELECT
desired_state,
latest_successful_sync,
latest_sync
FROM aws.proton.service_instance_sync_status
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
