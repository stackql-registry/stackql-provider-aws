--- 
title: domain_names
hide_title: false
hide_table_of_contents: false
keywords:
  - domain_names
  - opensearch
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the domain_names resource in the aws opensearch service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>domain_names</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="domain_names" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.opensearch.domain_names" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_domain_names"
    values={[
        { label: 'list_domain_names', value: 'list_domain_names' }
    ]}
>
<TabItem value="list_domain_names">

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
    <td><CopyableCode code="domain_names" /></td>
    <td><code>array</code></td>
    <td>The names of all OpenSearch Service domains owned by the current user and their respective engine types.</td>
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
    <td><a href="#list_domain_names"><CopyableCode code="list_domain_names" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-engineType"><code>engineType</code></a></td>
    <td>Returns the names of all Amazon OpenSearch Service domains owned by the current user in the active Region.</td>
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
<tr id="parameter-engineType">
    <td><CopyableCode code="engineType" /></td>
    <td><code>string</code></td>
    <td>Filters the output by domain engine type.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_domain_names"
    values={[
        { label: 'list_domain_names', value: 'list_domain_names' }
    ]}
>
<TabItem value="list_domain_names">

Returns the names of all Amazon OpenSearch Service domains owned by the current user in the active Region.

```sql
SELECT
domain_names
FROM aws.opensearch.domain_names
WHERE region = '{{ region }}' -- required
AND engineType = '{{ engineType }}'
;
```
</TabItem>
</Tabs>
