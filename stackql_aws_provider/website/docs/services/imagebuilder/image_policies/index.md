--- 
title: image_policies
hide_title: false
hide_table_of_contents: false
keywords:
  - image_policies
  - imagebuilder
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the image_policies resource in the aws imagebuilder service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>image_policies</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="image_policies" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.imagebuilder.image_policies" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_image_policy"
    values={[
        { label: 'get_image_policy', value: 'get_image_policy' }
    ]}
>
<TabItem value="get_image_policy">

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
    <td><CopyableCode code="policy" /></td>
    <td><code>string</code></td>
    <td>The image policy object.</td>
</tr>
<tr>
    <td><CopyableCode code="request_id" /></td>
    <td><code>string</code></td>
    <td>The request ID that uniquely identifies this request.</td>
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
    <td><a href="#get_image_policy"><CopyableCode code="get_image_policy" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-imageArn"><code>imageArn</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Gets an image policy.</td>
</tr>
<tr>
    <td><a href="#put_image_policy"><CopyableCode code="put_image_policy" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-region"><code>region</code></a>, <a href="#parameter-imageArn"><code>imageArn</code></a>, <a href="#parameter-policy"><code>policy</code></a></td>
    <td></td>
    <td>Applies a policy to an image. We recommend that you call the RAM API CreateResourceShare to share resources. If you call the Image Builder API PutImagePolicy, you must also call the RAM API PromoteResourceShareCreatedFromPolicy in order for the resource to be visible to all principals with whom the resource is shared.</td>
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
<tr id="parameter-imageArn">
    <td><CopyableCode code="imageArn" /></td>
    <td><code>string</code></td>
    <td>The Amazon Resource Name (ARN) of the image whose policy you want to retrieve.</td>
</tr>
<tr id="parameter-region">
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>AWS region (default: us-east-1)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_image_policy"
    values={[
        { label: 'get_image_policy', value: 'get_image_policy' }
    ]}
>
<TabItem value="get_image_policy">

Gets an image policy.

```sql
SELECT
policy,
request_id
FROM aws.imagebuilder.image_policies
WHERE imageArn = '{{ imageArn }}' -- required
AND region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="put_image_policy"
    values={[
        { label: 'put_image_policy', value: 'put_image_policy' }
    ]}
>
<TabItem value="put_image_policy">

Applies a policy to an image. We recommend that you call the RAM API CreateResourceShare to share resources. If you call the Image Builder API PutImagePolicy, you must also call the RAM API PromoteResourceShareCreatedFromPolicy in order for the resource to be visible to all principals with whom the resource is shared.

```sql
REPLACE aws.imagebuilder.image_policies
SET 
imageArn = '{{ imageArn }}',
policy = '{{ policy }}'
WHERE 
region = '{{ region }}' --required
AND imageArn = '{{ imageArn }}' --required
AND policy = '{{ policy }}' --required
RETURNING
image_arn,
request_id;
```
</TabItem>
</Tabs>
