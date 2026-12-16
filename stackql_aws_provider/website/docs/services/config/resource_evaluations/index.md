--- 
title: resource_evaluations
hide_title: false
hide_table_of_contents: false
keywords:
  - resource_evaluations
  - config
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the resource_evaluations resource in the aws config service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>resource_evaluations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="resource_evaluations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.config.resource_evaluations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_resource_evaluations"
    values={[
        { label: 'list_resource_evaluations', value: 'list_resource_evaluations' }
    ]}
>
<TabItem value="list_resource_evaluations">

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
    <td><CopyableCode code="evaluation_mode" /></td>
    <td><code>string</code></td>
    <td>The mode of an evaluation. The valid values are Detective or Proactive. (DETECTIVE, PROACTIVE)</td>
</tr>
<tr>
    <td><CopyableCode code="evaluation_start_timestamp" /></td>
    <td><code>string (date-time)</code></td>
    <td>The starting time of an execution.</td>
</tr>
<tr>
    <td><CopyableCode code="resource_evaluation_id" /></td>
    <td><code>string</code></td>
    <td>The ResourceEvaluationId of a evaluation.</td>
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
    <td><a href="#list_resource_evaluations"><CopyableCode code="list_resource_evaluations" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Returns a list of proactive resource evaluations.</td>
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
    defaultValue="list_resource_evaluations"
    values={[
        { label: 'list_resource_evaluations', value: 'list_resource_evaluations' }
    ]}
>
<TabItem value="list_resource_evaluations">

Returns a list of proactive resource evaluations.

```sql
SELECT
evaluation_mode,
evaluation_start_timestamp,
resource_evaluation_id
FROM aws.config.resource_evaluations
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
