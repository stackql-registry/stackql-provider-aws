--- 
title: scaling_plan_resource_forecast_datas
hide_title: false
hide_table_of_contents: false
keywords:
  - scaling_plan_resource_forecast_datas
  - autoscaling_plans
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the scaling_plan_resource_forecast_datas resource in the aws autoscaling_plans service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>scaling_plan_resource_forecast_datas</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="scaling_plan_resource_forecast_datas" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.autoscaling_plans.scaling_plan_resource_forecast_datas" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_scaling_plan_resource_forecast_data"
    values={[
        { label: 'get_scaling_plan_resource_forecast_data', value: 'get_scaling_plan_resource_forecast_data' }
    ]}
>
<TabItem value="get_scaling_plan_resource_forecast_data">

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
    <td><CopyableCode code="datapoints" /></td>
    <td><code>array</code></td>
    <td>The data points to return.</td>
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
    <td><a href="#get_scaling_plan_resource_forecast_data"><CopyableCode code="get_scaling_plan_resource_forecast_data" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Retrieves the forecast data for a scalable resource. Capacity forecasts are represented as predicted values, or data points, that are calculated using historical data points from a specified CloudWatch load metric. Data points are available for up to 56 days.</td>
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
    defaultValue="get_scaling_plan_resource_forecast_data"
    values={[
        { label: 'get_scaling_plan_resource_forecast_data', value: 'get_scaling_plan_resource_forecast_data' }
    ]}
>
<TabItem value="get_scaling_plan_resource_forecast_data">

Retrieves the forecast data for a scalable resource. Capacity forecasts are represented as predicted values, or data points, that are calculated using historical data points from a specified CloudWatch load metric. Data points are available for up to 56 days.

```sql
SELECT
datapoints
FROM aws.autoscaling_plans.scaling_plan_resource_forecast_datas
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
