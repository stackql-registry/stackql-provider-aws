--- 
title: organization_custom_rule_policies
hide_title: false
hide_table_of_contents: false
keywords:
  - organization_custom_rule_policies
  - config
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the organization_custom_rule_policies resource in the aws config service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>organization_custom_rule_policies</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="organization_custom_rule_policies" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.config.organization_custom_rule_policies" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_organization_custom_rule_policy"
    values={[
        { label: 'get_organization_custom_rule_policy', value: 'get_organization_custom_rule_policy' }
    ]}
>
<TabItem value="get_organization_custom_rule_policy">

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
    <td><CopyableCode code="policy_text" /></td>
    <td><code>string</code></td>
    <td>The policy definition containing the logic for your organization Config Custom Policy rule.</td>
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
    <td><a href="#get_organization_custom_rule_policy"><CopyableCode code="get_organization_custom_rule_policy" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Returns the policy definition containing the logic for your organization Config Custom Policy rule.</td>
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
    defaultValue="get_organization_custom_rule_policy"
    values={[
        { label: 'get_organization_custom_rule_policy', value: 'get_organization_custom_rule_policy' }
    ]}
>
<TabItem value="get_organization_custom_rule_policy">

Returns the policy definition containing the logic for your organization Config Custom Policy rule.

```sql
SELECT
policy_text
FROM aws.config.organization_custom_rule_policies
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
