--- 
title: integrated_resources
hide_title: false
hide_table_of_contents: false
keywords:
  - integrated_resources
  - securityagent
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the integrated_resources resource in the aws securityagent service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>integrated_resources</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="integrated_resources" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.securityagent.integrated_resources" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_integrated_resources"
    values={[
        { label: 'list_integrated_resources', value: 'list_integrated_resources' }
    ]}
>
<TabItem value="list_integrated_resources">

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
    <td><CopyableCode code="capabilities" /></td>
    <td><code>object</code></td>
    <td>The capabilities enabled for the integrated resource.</td>
</tr>
<tr>
    <td><CopyableCode code="integration_id" /></td>
    <td><code>string</code></td>
    <td>Unique identifier for an integration.</td>
</tr>
<tr>
    <td><CopyableCode code="resource" /></td>
    <td><code>object</code></td>
    <td>The metadata for the integrated resource.</td>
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
    <td><a href="#list_integrated_resources"><CopyableCode code="list_integrated_resources" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Lists the integrated resources for an agent space, optionally filtered by integration or resource type.</td>
</tr>
<tr>
    <td><a href="#update_integrated_resources"><CopyableCode code="update_integrated_resources" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-region"><code>region</code></a>, <a href="#parameter-agentSpaceId"><code>agentSpaceId</code></a>, <a href="#parameter-integrationId"><code>integrationId</code></a>, <a href="#parameter-items"><code>items</code></a></td>
    <td></td>
    <td>Updates the integrated resources for an agent space, including their capabilities.</td>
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
    defaultValue="list_integrated_resources"
    values={[
        { label: 'list_integrated_resources', value: 'list_integrated_resources' }
    ]}
>
<TabItem value="list_integrated_resources">

Lists the integrated resources for an agent space, optionally filtered by integration or resource type.

```sql
SELECT
capabilities,
integration_id,
resource
FROM aws.securityagent.integrated_resources
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_integrated_resources"
    values={[
        { label: 'update_integrated_resources', value: 'update_integrated_resources' }
    ]}
>
<TabItem value="update_integrated_resources">

Updates the integrated resources for an agent space, including their capabilities.

```sql
UPDATE aws.securityagent.integrated_resources
SET 
agentSpaceId = '{{ agentSpaceId }}',
integrationId = '{{ integrationId }}',
items = '{{ items }}'
WHERE 
region = '{{ region }}' --required
AND agentSpaceId = '{{ agentSpaceId }}' --required
AND integrationId = '{{ integrationId }}' --required
AND items = '{{ items }}' --required;
```
</TabItem>
</Tabs>
