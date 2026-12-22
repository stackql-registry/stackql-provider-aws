--- 
title: resource_payment_tokens
hide_title: false
hide_table_of_contents: false
keywords:
  - resource_payment_tokens
  - bedrock_agentcore
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the resource_payment_tokens resource in the aws bedrock_agentcore service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>resource_payment_tokens</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="resource_payment_tokens" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.bedrock_agentcore.resource_payment_tokens" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_resource_payment_token"
    values={[
        { label: 'get_resource_payment_token', value: 'get_resource_payment_token' }
    ]}
>
<TabItem value="get_resource_payment_token">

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
    <td><CopyableCode code="coinbase_cdp_token_response" /></td>
    <td><code>object</code></td>
    <td>The Coinbase CDP token response.</td>
</tr>
<tr>
    <td><CopyableCode code="stripe_privy_token_response" /></td>
    <td><code>object</code></td>
    <td>The Stripe Privy token response.</td>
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
    <td><a href="#get_resource_payment_token"><CopyableCode code="get_resource_payment_token" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Generates authentication tokens for payment providers that use vendor-specific authentication mechanisms.</td>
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
    defaultValue="get_resource_payment_token"
    values={[
        { label: 'get_resource_payment_token', value: 'get_resource_payment_token' }
    ]}
>
<TabItem value="get_resource_payment_token">

Generates authentication tokens for payment providers that use vendor-specific authentication mechanisms.

```sql
SELECT
coinbase_cdp_token_response,
stripe_privy_token_response
FROM aws.bedrock_agentcore.resource_payment_tokens
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
