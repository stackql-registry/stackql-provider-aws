--- 
title: invoice_summaries
hide_title: false
hide_table_of_contents: false
keywords:
  - invoice_summaries
  - invoicing
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the invoice_summaries resource in the aws invoicing service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>invoice_summaries</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="invoice_summaries" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.invoicing.invoice_summaries" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_invoice_summaries"
    values={[
        { label: 'list_invoice_summaries', value: 'list_invoice_summaries' }
    ]}
>
<TabItem value="list_invoice_summaries">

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
    <td><CopyableCode code="account_id" /></td>
    <td><code>string</code></td>
    <td>The Amazon Web Services account ID. (pattern: &lt;code&gt;\d&#123;12&#125;&lt;/code&gt;)</td>
</tr>
<tr>
    <td><CopyableCode code="base_currency_amount" /></td>
    <td><code>object</code></td>
    <td>The summary with the product and service currency.</td>
</tr>
<tr>
    <td><CopyableCode code="bill_source_accounts" /></td>
    <td><code>array</code></td>
    <td>The list of Amazon Web Services account IDs that are the bill source of the invoice. Currently, only a single bill source account is returned.</td>
</tr>
<tr>
    <td><CopyableCode code="bill_source_accounts_total_count" /></td>
    <td><code>integer</code></td>
    <td>The total number of accounts that are the bill source of the invoice.</td>
</tr>
<tr>
    <td><CopyableCode code="bill_type" /></td>
    <td><code>string</code></td>
    <td>The type of the bill. (ANNIVERSARY, PURCHASE, REFUND)</td>
</tr>
<tr>
    <td><CopyableCode code="billing_period" /></td>
    <td><code>object</code></td>
    <td>The billing period of the invoice-related document.</td>
</tr>
<tr>
    <td><CopyableCode code="commercial_invoice_id" /></td>
    <td><code>string</code></td>
    <td>The commercial invoice ID. This is only applicable for tax invoices and identifies the associated commercial invoice. (pattern: &lt;code&gt;&#91;\s\S&#93;*&lt;/code&gt;)</td>
</tr>
<tr>
    <td><CopyableCode code="due_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>The invoice due date.</td>
</tr>
<tr>
    <td><CopyableCode code="einvoice_delivery_status" /></td>
    <td><code>string</code></td>
    <td>The e-invoice delivery status. (DELIVERED, NOT_DELIVERED)</td>
</tr>
<tr>
    <td><CopyableCode code="entity" /></td>
    <td><code>object</code></td>
    <td>The organization name providing Amazon Web Services services.</td>
</tr>
<tr>
    <td><CopyableCode code="invoice_frequency" /></td>
    <td><code>string</code></td>
    <td>The frequency of the invoice. (ONE_TIME, RECURRING)</td>
</tr>
<tr>
    <td><CopyableCode code="invoice_id" /></td>
    <td><code>string</code></td>
    <td>The invoice ID. (pattern: &lt;code&gt;&#91;\s\S&#93;*&lt;/code&gt;)</td>
</tr>
<tr>
    <td><CopyableCode code="invoice_type" /></td>
    <td><code>string</code></td>
    <td>The type of invoice. (INVOICE, CREDIT_MEMO, PAYMENT_RECEIPT)</td>
</tr>
<tr>
    <td><CopyableCode code="issued_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>The issued date of the invoice.</td>
</tr>
<tr>
    <td><CopyableCode code="original_invoice_id" /></td>
    <td><code>string</code></td>
    <td>The initial or original invoice ID. (pattern: &lt;code&gt;&#91;\s\S&#93;*&lt;/code&gt;)</td>
</tr>
<tr>
    <td><CopyableCode code="payment_currency_amount" /></td>
    <td><code>object</code></td>
    <td>The summary with the customer configured currency.</td>
</tr>
<tr>
    <td><CopyableCode code="purchase_order_number" /></td>
    <td><code>string</code></td>
    <td>The purchase order number associated to the invoice. (pattern: &lt;code&gt;&#91;\s\S&#93;*&lt;/code&gt;)</td>
</tr>
<tr>
    <td><CopyableCode code="receiver_role" /></td>
    <td><code>string</code></td>
    <td>The role of the invoice receiver. (SELLER, RESELLER, BUYER)</td>
</tr>
<tr>
    <td><CopyableCode code="tax_authority_status" /></td>
    <td><code>string</code></td>
    <td>The current status of an invoice as reported to the tax authority. This captures scenarios where an invoice may be cancelled after issuance. (ISSUED, CANCELLED)</td>
</tr>
<tr>
    <td><CopyableCode code="tax_currency_amount" /></td>
    <td><code>object</code></td>
    <td>The summary with the tax currency.</td>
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
    <td><a href="#list_invoice_summaries"><CopyableCode code="list_invoice_summaries" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Retrieves your invoice details programmatically, without line item details.</td>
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
    defaultValue="list_invoice_summaries"
    values={[
        { label: 'list_invoice_summaries', value: 'list_invoice_summaries' }
    ]}
>
<TabItem value="list_invoice_summaries">

Retrieves your invoice details programmatically, without line item details.

```sql
SELECT
account_id,
base_currency_amount,
bill_source_accounts,
bill_source_accounts_total_count,
bill_type,
billing_period,
commercial_invoice_id,
due_date,
einvoice_delivery_status,
entity,
invoice_frequency,
invoice_id,
invoice_type,
issued_date,
original_invoice_id,
payment_currency_amount,
purchase_order_number,
receiver_role,
tax_authority_status,
tax_currency_amount
FROM aws.invoicing.invoice_summaries
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
