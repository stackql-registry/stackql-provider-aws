--- 
title: bill_estimate_commitments
hide_title: false
hide_table_of_contents: false
keywords:
  - bill_estimate_commitments
  - bcm_pricing_calculator
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the bill_estimate_commitments resource in the aws bcm_pricing_calculator service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>bill_estimate_commitments</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="bill_estimate_commitments" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.bcm_pricing_calculator.bill_estimate_commitments" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_bill_estimate_commitments"
    values={[
        { label: 'list_bill_estimate_commitments', value: 'list_bill_estimate_commitments' }
    ]}
>
<TabItem value="list_bill_estimate_commitments">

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
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of the commitment. (pattern: &lt;code&gt;&#91;a-f0-9&#93;&#123;8&#125;-&#91;a-f0-9&#93;&#123;4&#125;-&#91;a-f0-9&#93;&#123;4&#125;-&#91;a-f0-9&#93;&#123;4&#125;-&#91;a-f0-9&#93;&#123;12&#125;&lt;/code&gt;)</td>
</tr>
<tr>
    <td><CopyableCode code="monthly_payment" /></td>
    <td><code>object</code></td>
    <td>The monthly payment amount for this commitment, if applicable.</td>
</tr>
<tr>
    <td><CopyableCode code="offering_id" /></td>
    <td><code>string</code></td>
    <td>The identifier of the specific offering associated with this commitment. (pattern: &lt;code&gt;&#91;a-f0-9&#93;&#123;8&#125;-&#91;a-f0-9&#93;&#123;4&#125;-&#91;a-f0-9&#93;&#123;4&#125;-&#91;a-f0-9&#93;&#123;4&#125;-&#91;a-f0-9&#93;&#123;12&#125;&lt;/code&gt;)</td>
</tr>
<tr>
    <td><CopyableCode code="payment_option" /></td>
    <td><code>string</code></td>
    <td>The payment option chosen for this commitment (e.g., All Upfront, Partial Upfront, No Upfront).</td>
</tr>
<tr>
    <td><CopyableCode code="purchase_agreement_type" /></td>
    <td><code>string</code></td>
    <td>The type of purchase agreement (e.g., Reserved Instance, Savings Plan). (SAVINGS_PLANS, RESERVED_INSTANCE)</td>
</tr>
<tr>
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>The Amazon Web Services region associated with this commitment.</td>
</tr>
<tr>
    <td><CopyableCode code="term_length" /></td>
    <td><code>string</code></td>
    <td>The length of the commitment term.</td>
</tr>
<tr>
    <td><CopyableCode code="upfront_payment" /></td>
    <td><code>object</code></td>
    <td>The upfront payment amount for this commitment, if applicable.</td>
</tr>
<tr>
    <td><CopyableCode code="usage_account_id" /></td>
    <td><code>string</code></td>
    <td>The Amazon Web Services account ID associated with this commitment. (pattern: &lt;code&gt;\d&#123;12&#125;&lt;/code&gt;)</td>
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
    <td><a href="#list_bill_estimate_commitments"><CopyableCode code="list_bill_estimate_commitments" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Lists the commitments associated with a bill estimate.</td>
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
    defaultValue="list_bill_estimate_commitments"
    values={[
        { label: 'list_bill_estimate_commitments', value: 'list_bill_estimate_commitments' }
    ]}
>
<TabItem value="list_bill_estimate_commitments">

Lists the commitments associated with a bill estimate.

```sql
SELECT
id,
monthly_payment,
offering_id,
payment_option,
purchase_agreement_type,
region,
term_length,
upfront_payment,
usage_account_id
FROM aws.bcm_pricing_calculator.bill_estimate_commitments
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
