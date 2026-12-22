--- 
title: provisioning_claims
hide_title: false
hide_table_of_contents: false
keywords:
  - provisioning_claims
  - iot
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the provisioning_claims resource in the aws iot service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>provisioning_claims</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="provisioning_claims" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.iot.provisioning_claims" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

`SELECT` not supported for this resource, use `SHOW METHODS` to view available operations for the resource.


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
    <td><a href="#create_provisioning_claim"><CopyableCode code="create_provisioning_claim" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-template_name"><code>template_name</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Creates a provisioning claim. Requires permission to access the CreateProvisioningClaim action.</td>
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
<tr id="parameter-template_name">
    <td><CopyableCode code="template_name" /></td>
    <td><code>string</code></td>
    <td>The name of the provisioning template to use.</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="create_provisioning_claim"
    values={[
        { label: 'create_provisioning_claim', value: 'create_provisioning_claim' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_provisioning_claim">

Creates a provisioning claim. Requires permission to access the CreateProvisioningClaim action.

```sql
INSERT INTO aws.iot.provisioning_claims (
template_name,
region
)
SELECT 
'{{ template_name }}',
'{{ region }}'
RETURNING
certificate_id,
certificate_pem,
expiration,
key_pair
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: provisioning_claims
  props:
    - name: template_name
      value: "{{ template_name }}"
      description: Required parameter for the provisioning_claims resource.
    - name: region
      value: "{{ region }}"
      description: Required parameter for the provisioning_claims resource.
`}</CodeBlock>

</TabItem>
</Tabs>
