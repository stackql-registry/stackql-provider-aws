--- 
title: estimated_water_allocation_dimension_values
hide_title: false
hide_table_of_contents: false
keywords:
  - estimated_water_allocation_dimension_values
  - sustainability
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the estimated_water_allocation_dimension_values resource in the aws sustainability service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>estimated_water_allocation_dimension_values</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="estimated_water_allocation_dimension_values" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.sustainability.estimated_water_allocation_dimension_values" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_estimated_water_allocation_dimension_values"
    values={[
        { label: 'get_estimated_water_allocation_dimension_values', value: 'get_estimated_water_allocation_dimension_values' }
    ]}
>
<TabItem value="get_estimated_water_allocation_dimension_values">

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
    <td><CopyableCode code="dimension" /></td>
    <td><code>string</code></td>
    <td>Specifies the dimensions available for grouping and filtering environmental impact data. (USAGE_ACCOUNT_ID, REGION, SERVICE)</td>
</tr>
<tr>
    <td><CopyableCode code="value" /></td>
    <td><code>string</code></td>
    <td>The value for the specified dimension. Valid values vary based on the dimension type (e.g., us-east-1 for the REGION dimension, AmazonEC2 for the SERVICE dimension).</td>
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
    <td><a href="#get_estimated_water_allocation_dimension_values"><CopyableCode code="get_estimated_water_allocation_dimension_values" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Returns the possible dimension values available for a customer's account. We recommend using pagination to ensure that the operation returns quickly and successfully.</td>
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
    defaultValue="get_estimated_water_allocation_dimension_values"
    values={[
        { label: 'get_estimated_water_allocation_dimension_values', value: 'get_estimated_water_allocation_dimension_values' }
    ]}
>
<TabItem value="get_estimated_water_allocation_dimension_values">

Returns the possible dimension values available for a customer's account. We recommend using pagination to ensure that the operation returns quickly and successfully.

```sql
SELECT
dimension,
value
FROM aws.sustainability.estimated_water_allocation_dimension_values
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
