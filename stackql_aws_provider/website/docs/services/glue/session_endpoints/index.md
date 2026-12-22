--- 
title: session_endpoints
hide_title: false
hide_table_of_contents: false
keywords:
  - session_endpoints
  - glue
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the session_endpoints resource in the aws glue service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>session_endpoints</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="session_endpoints" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.glue.session_endpoints" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_session_endpoint"
    values={[
        { label: 'get_session_endpoint', value: 'get_session_endpoint' }
    ]}
>
<TabItem value="get_session_endpoint">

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
    <td><CopyableCode code="auth_token" /></td>
    <td><code>string</code></td>
    <td>The authentication token to include in requests to the Spark Connect endpoint.</td>
</tr>
<tr>
    <td><CopyableCode code="auth_token_expiration_time" /></td>
    <td><code>string (date-time)</code></td>
    <td>The time at which the authentication token expires.</td>
</tr>
<tr>
    <td><CopyableCode code="url" /></td>
    <td><code>string</code></td>
    <td>The Spark Connect endpoint URL for the session. (pattern: &lt;code&gt;^sc:​//.*$&lt;/code&gt;)</td>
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
    <td><a href="#get_session_endpoint"><CopyableCode code="get_session_endpoint" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Returns the Spark Connect endpoint URL and authentication token for an interactive session.</td>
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
    defaultValue="get_session_endpoint"
    values={[
        { label: 'get_session_endpoint', value: 'get_session_endpoint' }
    ]}
>
<TabItem value="get_session_endpoint">

Returns the Spark Connect endpoint URL and authentication token for an interactive session.

```sql
SELECT
auth_token,
auth_token_expiration_time,
url
FROM aws.glue.session_endpoints
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
