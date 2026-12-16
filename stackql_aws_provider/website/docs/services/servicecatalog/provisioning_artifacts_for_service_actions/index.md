--- 
title: provisioning_artifacts_for_service_actions
hide_title: false
hide_table_of_contents: false
keywords:
  - provisioning_artifacts_for_service_actions
  - servicecatalog
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the provisioning_artifacts_for_service_actions resource in the aws servicecatalog service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>provisioning_artifacts_for_service_actions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="provisioning_artifacts_for_service_actions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.servicecatalog.provisioning_artifacts_for_service_actions" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_provisioning_artifacts_for_service_action"
    values={[
        { label: 'list_provisioning_artifacts_for_service_action', value: 'list_provisioning_artifacts_for_service_action' }
    ]}
>
<TabItem value="list_provisioning_artifacts_for_service_action">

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
    <td><CopyableCode code="product_view_summary" /></td>
    <td><code>object</code></td>
    <td>Summary information about a product view.</td>
</tr>
<tr>
    <td><CopyableCode code="provisioning_artifact" /></td>
    <td><code>object</code></td>
    <td>Information about a provisioning artifact. A provisioning artifact is also known as a product version.</td>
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
    <td><a href="#list_provisioning_artifacts_for_service_action"><CopyableCode code="list_provisioning_artifacts_for_service_action" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Lists all provisioning artifacts (also known as versions) for the specified self-service action.</td>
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
    defaultValue="list_provisioning_artifacts_for_service_action"
    values={[
        { label: 'list_provisioning_artifacts_for_service_action', value: 'list_provisioning_artifacts_for_service_action' }
    ]}
>
<TabItem value="list_provisioning_artifacts_for_service_action">

Lists all provisioning artifacts (also known as versions) for the specified self-service action.

```sql
SELECT
product_view_summary,
provisioning_artifact
FROM aws.servicecatalog.provisioning_artifacts_for_service_actions
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
