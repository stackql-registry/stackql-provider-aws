--- 
title: storages
hide_title: false
hide_table_of_contents: false
keywords:
  - storages
  - redshift
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the storages resource in the aws redshift service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>storages</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="storages" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.redshift.storages" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="describe_storage"
    values={[
        { label: 'describe_storage', value: 'describe_storage' }
    ]}
>
<TabItem value="describe_storage">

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
    <td><CopyableCode code="total_backup_size_in_mega_bytes" /></td>
    <td><code>number</code></td>
    <td>The total amount of storage currently used for snapshots.</td>
</tr>
<tr>
    <td><CopyableCode code="total_provisioned_storage_in_mega_bytes" /></td>
    <td><code>number</code></td>
    <td>The total amount of storage currently provisioned.</td>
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
    <td><a href="#describe_storage"><CopyableCode code="describe_storage" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Returns account level backups storage size and provisional storage.</td>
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
    defaultValue="describe_storage"
    values={[
        { label: 'describe_storage', value: 'describe_storage' }
    ]}
>
<TabItem value="describe_storage">

Returns account level backups storage size and provisional storage.

```sql
SELECT
total_backup_size_in_mega_bytes,
total_provisioned_storage_in_mega_bytes
FROM aws.redshift.storages
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
