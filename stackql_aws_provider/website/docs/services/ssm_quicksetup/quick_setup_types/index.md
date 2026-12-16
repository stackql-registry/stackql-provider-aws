--- 
title: quick_setup_types
hide_title: false
hide_table_of_contents: false
keywords:
  - quick_setup_types
  - ssm_quicksetup
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the quick_setup_types resource in the aws ssm_quicksetup service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>quick_setup_types</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="quick_setup_types" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.ssm_quicksetup.quick_setup_types" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_quick_setup_types"
    values={[
        { label: 'list_quick_setup_types', value: 'list_quick_setup_types' }
    ]}
>
<TabItem value="list_quick_setup_types">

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
    <td><CopyableCode code="quick_setup_type_list" /></td>
    <td><code>array</code></td>
    <td>An array of Quick Setup types.</td>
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
    <td><a href="#list_quick_setup_types"><CopyableCode code="list_quick_setup_types" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Returns the available Quick Setup types.</td>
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
    defaultValue="list_quick_setup_types"
    values={[
        { label: 'list_quick_setup_types', value: 'list_quick_setup_types' }
    ]}
>
<TabItem value="list_quick_setup_types">

Returns the available Quick Setup types.

```sql
SELECT
quick_setup_type_list
FROM aws.ssm_quicksetup.quick_setup_types
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
