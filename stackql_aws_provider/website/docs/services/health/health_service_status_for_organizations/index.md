--- 
title: health_service_status_for_organizations
hide_title: false
hide_table_of_contents: false
keywords:
  - health_service_status_for_organizations
  - health
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the health_service_status_for_organizations resource in the aws health service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>health_service_status_for_organizations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="health_service_status_for_organizations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.health.health_service_status_for_organizations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="describe_health_service_status_for_organization"
    values={[
        { label: 'describe_health_service_status_for_organization', value: 'describe_health_service_status_for_organization' }
    ]}
>
<TabItem value="describe_health_service_status_for_organization">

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
    <td><CopyableCode code="health_service_access_status_for_organization" /></td>
    <td><code>string</code></td>
    <td>Information about the status of enabling or disabling the Health organizational view feature in your organization. Valid values are ENABLED | DISABLED | PENDING.</td>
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
    <td><a href="#describe_health_service_status_for_organization"><CopyableCode code="describe_health_service_status_for_organization" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>This operation provides status information on enabling or disabling Health to work with your organization. To call this operation, you must use the organization's management account.</td>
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
    defaultValue="describe_health_service_status_for_organization"
    values={[
        { label: 'describe_health_service_status_for_organization', value: 'describe_health_service_status_for_organization' }
    ]}
>
<TabItem value="describe_health_service_status_for_organization">

This operation provides status information on enabling or disabling Health to work with your organization. To call this operation, you must use the organization's management account.

```sql
SELECT
health_service_access_status_for_organization
FROM aws.health.health_service_status_for_organizations
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
