--- 
title: workload_access_token_for_user_ids
hide_title: false
hide_table_of_contents: false
keywords:
  - workload_access_token_for_user_ids
  - bedrock_agentcore
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the workload_access_token_for_user_ids resource in the aws bedrock_agentcore service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>workload_access_token_for_user_ids</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="workload_access_token_for_user_ids" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.bedrock_agentcore.workload_access_token_for_user_ids" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_workload_access_token_for_user_id"
    values={[
        { label: 'get_workload_access_token_for_user_id', value: 'get_workload_access_token_for_user_id' }
    ]}
>
<TabItem value="get_workload_access_token_for_user_id">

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
    <td><CopyableCode code="workload_access_token" /></td>
    <td><code>string</code></td>
    <td>The access token for the specified workload.</td>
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
    <td><a href="#get_workload_access_token_for_user_id"><CopyableCode code="get_workload_access_token_for_user_id" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Obtains a workload access token for agentic workloads acting on behalf of a user, using the user's ID.</td>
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
    defaultValue="get_workload_access_token_for_user_id"
    values={[
        { label: 'get_workload_access_token_for_user_id', value: 'get_workload_access_token_for_user_id' }
    ]}
>
<TabItem value="get_workload_access_token_for_user_id">

Obtains a workload access token for agentic workloads acting on behalf of a user, using the user's ID.

```sql
SELECT
workload_access_token
FROM aws.bedrock_agentcore.workload_access_token_for_user_ids
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
