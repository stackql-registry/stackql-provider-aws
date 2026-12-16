--- 
title: computation_model_resolve_to_resources
hide_title: false
hide_table_of_contents: false
keywords:
  - computation_model_resolve_to_resources
  - iotsitewise
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the computation_model_resolve_to_resources resource in the aws iotsitewise service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>computation_model_resolve_to_resources</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="computation_model_resolve_to_resources" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.iotsitewise.computation_model_resolve_to_resources" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_computation_model_resolve_to_resources"
    values={[
        { label: 'list_computation_model_resolve_to_resources', value: 'list_computation_model_resolve_to_resources' }
    ]}
>
<TabItem value="list_computation_model_resolve_to_resources">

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
    <td><CopyableCode code="resolve_to" /></td>
    <td><code>object</code></td>
    <td>The detailed resource this execution summary resolves to.</td>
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
    <td><a href="#list_computation_model_resolve_to_resources"><CopyableCode code="list_computation_model_resolve_to_resources" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-computation_model_id"><code>computation_model_id</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-nextToken"><code>nextToken</code></a>, <a href="#parameter-maxResults"><code>maxResults</code></a></td>
    <td>Lists all distinct resources that are resolved from the executed actions of the computation model.</td>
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
<tr id="parameter-computation_model_id">
    <td><CopyableCode code="computation_model_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the computation model for which to list resolved resources.</td>
</tr>
<tr id="parameter-region">
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>AWS region (default: us-east-1)</td>
</tr>
<tr id="parameter-maxResults">
    <td><CopyableCode code="maxResults" /></td>
    <td><code>integer</code></td>
    <td>The maximum number of results returned for each paginated request.</td>
</tr>
<tr id="parameter-nextToken">
    <td><CopyableCode code="nextToken" /></td>
    <td><code>string</code></td>
    <td>The token used for the next set of paginated results.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_computation_model_resolve_to_resources"
    values={[
        { label: 'list_computation_model_resolve_to_resources', value: 'list_computation_model_resolve_to_resources' }
    ]}
>
<TabItem value="list_computation_model_resolve_to_resources">

Lists all distinct resources that are resolved from the executed actions of the computation model.

```sql
SELECT
resolve_to
FROM aws.iotsitewise.computation_model_resolve_to_resources
WHERE computation_model_id = '{{ computation_model_id }}' -- required
AND region = '{{ region }}' -- required
AND nextToken = '{{ nextToken }}'
AND maxResults = '{{ maxResults }}'
;
```
</TabItem>
</Tabs>
