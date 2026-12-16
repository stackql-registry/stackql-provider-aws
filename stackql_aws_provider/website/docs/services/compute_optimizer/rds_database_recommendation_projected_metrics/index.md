--- 
title: rds_database_recommendation_projected_metrics
hide_title: false
hide_table_of_contents: false
keywords:
  - rds_database_recommendation_projected_metrics
  - compute_optimizer
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the rds_database_recommendation_projected_metrics resource in the aws compute_optimizer service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>rds_database_recommendation_projected_metrics</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="rds_database_recommendation_projected_metrics" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.compute_optimizer.rds_database_recommendation_projected_metrics" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_rds_database_recommendation_projected_metrics"
    values={[
        { label: 'get_rds_database_recommendation_projected_metrics', value: 'get_rds_database_recommendation_projected_metrics' }
    ]}
>
<TabItem value="get_rds_database_recommendation_projected_metrics">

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
    <td><CopyableCode code="recommended_option_projected_metrics" /></td>
    <td><code>array</code></td>
    <td>An array of objects that describes the projected metrics.</td>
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
    <td><a href="#get_rds_database_recommendation_projected_metrics"><CopyableCode code="get_rds_database_recommendation_projected_metrics" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Returns the projected metrics of Aurora and RDS database recommendations.</td>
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
    defaultValue="get_rds_database_recommendation_projected_metrics"
    values={[
        { label: 'get_rds_database_recommendation_projected_metrics', value: 'get_rds_database_recommendation_projected_metrics' }
    ]}
>
<TabItem value="get_rds_database_recommendation_projected_metrics">

Returns the projected metrics of Aurora and RDS database recommendations.

```sql
SELECT
recommended_option_projected_metrics
FROM aws.compute_optimizer.rds_database_recommendation_projected_metrics
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
