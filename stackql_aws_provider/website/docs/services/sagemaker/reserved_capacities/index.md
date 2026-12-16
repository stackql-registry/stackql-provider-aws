--- 
title: reserved_capacities
hide_title: false
hide_table_of_contents: false
keywords:
  - reserved_capacities
  - sagemaker
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the reserved_capacities resource in the aws sagemaker service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>reserved_capacities</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="reserved_capacities" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.sagemaker.reserved_capacities" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="describe_reserved_capacity"
    values={[
        { label: 'describe_reserved_capacity', value: 'describe_reserved_capacity' }
    ]}
>
<TabItem value="describe_reserved_capacity">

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
    <td><CopyableCode code="availability_zone" /></td>
    <td><code>string</code></td>
    <td>The Availability Zone where the reserved capacity is provisioned. (pattern: &lt;code&gt;&#91;a-z&#93;+\-&#91;0-9a-z\-&#93;+&lt;/code&gt;)</td>
</tr>
<tr>
    <td><CopyableCode code="available_instance_count" /></td>
    <td><code>integer</code></td>
    <td>The number of instances currently available for use in this reserved capacity.</td>
</tr>
<tr>
    <td><CopyableCode code="duration_hours" /></td>
    <td><code>integer (int64)</code></td>
    <td>The total duration of the reserved capacity in hours.</td>
</tr>
<tr>
    <td><CopyableCode code="duration_minutes" /></td>
    <td><code>integer (int64)</code></td>
    <td>The number of minutes for the duration of the reserved capacity. For example, if a reserved capacity starts at 08:55 and ends at 11:30, the minutes field would be 35.</td>
</tr>
<tr>
    <td><CopyableCode code="end_time" /></td>
    <td><code>string (date-time)</code></td>
    <td>The timestamp when the reserved capacity expires.</td>
</tr>
<tr>
    <td><CopyableCode code="in_use_instance_count" /></td>
    <td><code>integer</code></td>
    <td>The number of instances currently in use from this reserved capacity.</td>
</tr>
<tr>
    <td><CopyableCode code="instance_type" /></td>
    <td><code>string</code></td>
    <td>The Amazon EC2 instance type used in the reserved capacity. (ml.p4d.24xlarge, ml.p5.48xlarge, ml.p5e.48xlarge, ml.p5en.48xlarge, ml.trn1.32xlarge, ml.trn2.48xlarge, ml.p6-b200.48xlarge, ml.p4de.24xlarge, ml.p6e-gb200.36xlarge, ml.p5.4xlarge, ml.p6-b300.48xlarge)</td>
</tr>
<tr>
    <td><CopyableCode code="reserved_capacity_arn" /></td>
    <td><code>string</code></td>
    <td>ARN of the reserved capacity. (pattern: &lt;code&gt;arn:aws&#91;a-z\-&#93;*:sagemaker:&#91;a-z0-9\-&#93;*:&#91;0-9&#93;&#123;12&#125;:reserved-capacity/.*&lt;/code&gt;)</td>
</tr>
<tr>
    <td><CopyableCode code="reserved_capacity_type" /></td>
    <td><code>string</code></td>
    <td>The type of reserved capacity. (UltraServer, Instance)</td>
</tr>
<tr>
    <td><CopyableCode code="start_time" /></td>
    <td><code>string (date-time)</code></td>
    <td>The timestamp when the reserved capacity becomes active.</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>The current status of the reserved capacity. (Pending, Active, Scheduled, Expired, Failed)</td>
</tr>
<tr>
    <td><CopyableCode code="total_instance_count" /></td>
    <td><code>integer</code></td>
    <td>The total number of instances allocated to this reserved capacity.</td>
</tr>
<tr>
    <td><CopyableCode code="ultra_server_summary" /></td>
    <td><code>object</code></td>
    <td>A summary of the UltraServer associated with this reserved capacity.</td>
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
    <td><a href="#describe_reserved_capacity"><CopyableCode code="describe_reserved_capacity" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Retrieves details about a reserved capacity.</td>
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
    defaultValue="describe_reserved_capacity"
    values={[
        { label: 'describe_reserved_capacity', value: 'describe_reserved_capacity' }
    ]}
>
<TabItem value="describe_reserved_capacity">

Retrieves details about a reserved capacity.

```sql
SELECT
availability_zone,
available_instance_count,
duration_hours,
duration_minutes,
end_time,
in_use_instance_count,
instance_type,
reserved_capacity_arn,
reserved_capacity_type,
start_time,
status,
total_instance_count,
ultra_server_summary
FROM aws.sagemaker.reserved_capacities
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
