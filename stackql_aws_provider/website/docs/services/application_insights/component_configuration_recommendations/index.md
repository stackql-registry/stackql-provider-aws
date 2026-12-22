--- 
title: component_configuration_recommendations
hide_title: false
hide_table_of_contents: false
keywords:
  - component_configuration_recommendations
  - application_insights
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the component_configuration_recommendations resource in the aws application_insights service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>component_configuration_recommendations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="component_configuration_recommendations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.application_insights.component_configuration_recommendations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="describe_component_configuration_recommendation"
    values={[
        { label: 'describe_component_configuration_recommendation', value: 'describe_component_configuration_recommendation' }
    ]}
>
<TabItem value="describe_component_configuration_recommendation">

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
    <td><CopyableCode code="component_configuration" /></td>
    <td><code>string</code></td>
    <td>The recommended configuration settings of the component. The value is the escaped JSON of the configuration. (pattern: &lt;code&gt;&#91;\S\s&#93;+&lt;/code&gt;)</td>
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
    <td><a href="#describe_component_configuration_recommendation"><CopyableCode code="describe_component_configuration_recommendation" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Describes the recommended monitoring configuration of the component.</td>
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
    defaultValue="describe_component_configuration_recommendation"
    values={[
        { label: 'describe_component_configuration_recommendation', value: 'describe_component_configuration_recommendation' }
    ]}
>
<TabItem value="describe_component_configuration_recommendation">

Describes the recommended monitoring configuration of the component.

```sql
SELECT
component_configuration
FROM aws.application_insights.component_configuration_recommendations
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
