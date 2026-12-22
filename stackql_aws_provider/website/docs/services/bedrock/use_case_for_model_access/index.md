--- 
title: use_case_for_model_access
hide_title: false
hide_table_of_contents: false
keywords:
  - use_case_for_model_access
  - bedrock
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the use_case_for_model_access resource in the aws bedrock service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>use_case_for_model_access</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="use_case_for_model_access" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.bedrock.use_case_for_model_access" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_use_case_for_model_access"
    values={[
        { label: 'get_use_case_for_model_access', value: 'get_use_case_for_model_access' }
    ]}
>
<TabItem value="get_use_case_for_model_access">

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
    <td><CopyableCode code="form_data" /></td>
    <td><code>string (byte)</code></td>
    <td>Get customer profile Response.</td>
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
    <td><a href="#get_use_case_for_model_access"><CopyableCode code="get_use_case_for_model_access" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Get usecase for model access.</td>
</tr>
<tr>
    <td><a href="#put_use_case_for_model_access"><CopyableCode code="put_use_case_for_model_access" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-region"><code>region</code></a>, <a href="#parameter-formData"><code>formData</code></a></td>
    <td></td>
    <td>Put usecase for model access.</td>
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
    defaultValue="get_use_case_for_model_access"
    values={[
        { label: 'get_use_case_for_model_access', value: 'get_use_case_for_model_access' }
    ]}
>
<TabItem value="get_use_case_for_model_access">

Get usecase for model access.

```sql
SELECT
form_data
FROM aws.bedrock.use_case_for_model_access
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="put_use_case_for_model_access"
    values={[
        { label: 'put_use_case_for_model_access', value: 'put_use_case_for_model_access' }
    ]}
>
<TabItem value="put_use_case_for_model_access">

Put usecase for model access.

```sql
REPLACE aws.bedrock.use_case_for_model_access
SET 
formData = '{{ formData }}'
WHERE 
region = '{{ region }}' --required
AND formData = '{{ formData }}' --required;
```
</TabItem>
</Tabs>
