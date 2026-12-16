--- 
title: resource_lf_tags
hide_title: false
hide_table_of_contents: false
keywords:
  - resource_lf_tags
  - lakeformation
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the resource_lf_tags resource in the aws lakeformation service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>resource_lf_tags</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="resource_lf_tags" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.lakeformation.resource_lf_tags" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_resource_lf_tags"
    values={[
        { label: 'get_resource_lf_tags', value: 'get_resource_lf_tags' }
    ]}
>
<TabItem value="get_resource_lf_tags">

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
    <td><CopyableCode code="lf_tag_on_database" /></td>
    <td><code>array</code></td>
    <td>A list of LF-tags applied to a database resource.</td>
</tr>
<tr>
    <td><CopyableCode code="lf_tags_on_columns" /></td>
    <td><code>array</code></td>
    <td>A list of LF-tags applied to a column resource.</td>
</tr>
<tr>
    <td><CopyableCode code="lf_tags_on_table" /></td>
    <td><code>array</code></td>
    <td>A list of LF-tags applied to a table resource.</td>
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
    <td><a href="#get_resource_lf_tags"><CopyableCode code="get_resource_lf_tags" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Returns the LF-tags applied to a resource.</td>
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
    defaultValue="get_resource_lf_tags"
    values={[
        { label: 'get_resource_lf_tags', value: 'get_resource_lf_tags' }
    ]}
>
<TabItem value="get_resource_lf_tags">

Returns the LF-tags applied to a resource.

```sql
SELECT
lf_tag_on_database,
lf_tags_on_columns,
lf_tags_on_table
FROM aws.lakeformation.resource_lf_tags
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
