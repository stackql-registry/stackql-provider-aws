--- 
title: service_graphs
hide_title: false
hide_table_of_contents: false
keywords:
  - service_graphs
  - xray
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the service_graphs resource in the aws xray service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>service_graphs</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="service_graphs" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.xray.service_graphs" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_service_graph"
    values={[
        { label: 'get_service_graph', value: 'get_service_graph' }
    ]}
>
<TabItem value="get_service_graph">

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
    <td>Identifier of the Amazon Web Services account in which the service runs.</td>
</tr>
<tr>
    <td><CopyableCode code="duration_histogram" /></td>
    <td><code>array</code></td>
    <td>A histogram that maps the spread of service durations.</td>
</tr>
<tr>
    <td><CopyableCode code="edges" /></td>
    <td><code>array</code></td>
    <td>Connections to downstream services.</td>
</tr>
<tr>
    <td><CopyableCode code="end_time" /></td>
    <td><code>string (date-time)</code></td>
    <td>The end time of the last segment that the service generated.</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>The canonical name of the service.</td>
</tr>
<tr>
    <td><CopyableCode code="names" /></td>
    <td><code>array</code></td>
    <td>A list of names for the service, including the canonical name.</td>
</tr>
<tr>
    <td><CopyableCode code="reference_id" /></td>
    <td><code>integer</code></td>
    <td>Identifier for the service. Unique within the service map.</td>
</tr>
<tr>
    <td><CopyableCode code="response_time_histogram" /></td>
    <td><code>array</code></td>
    <td>A histogram that maps the spread of service response times.</td>
</tr>
<tr>
    <td><CopyableCode code="root" /></td>
    <td><code>boolean</code></td>
    <td>Indicates that the service was the first service to process a request.</td>
</tr>
<tr>
    <td><CopyableCode code="start_time" /></td>
    <td><code>string (date-time)</code></td>
    <td>The start time of the first segment that the service generated.</td>
</tr>
<tr>
    <td><CopyableCode code="state" /></td>
    <td><code>string</code></td>
    <td>The service's state.</td>
</tr>
<tr>
    <td><CopyableCode code="summary_statistics" /></td>
    <td><code>object</code></td>
    <td>Aggregated statistics for the service.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of service. Amazon Web Services Resource - The type of an Amazon Web Services resource. For example, AWS::EC2::Instance for an application running on Amazon EC2 or AWS::DynamoDB::Table for an Amazon DynamoDB table that the application used. Amazon Web Services Service - The type of an Amazon Web Services service. For example, AWS::DynamoDB for downstream calls to Amazon DynamoDB that didn't target a specific table. client - Represents the clients that sent requests to a root service. remote - A downstream service of indeterminate type.</td>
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
    <td><a href="#get_service_graph"><CopyableCode code="get_service_graph" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Retrieves a document that describes services that process incoming requests, and downstream services that they call as a result. Root services process incoming requests and make calls to downstream services. Root services are applications that use the Amazon Web Services X-Ray SDK. Downstream services can be other applications, Amazon Web Services resources, HTTP web APIs, or SQL databases.</td>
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
    defaultValue="get_service_graph"
    values={[
        { label: 'get_service_graph', value: 'get_service_graph' }
    ]}
>
<TabItem value="get_service_graph">

Retrieves a document that describes services that process incoming requests, and downstream services that they call as a result. Root services process incoming requests and make calls to downstream services. Root services are applications that use the Amazon Web Services X-Ray SDK. Downstream services can be other applications, Amazon Web Services resources, HTTP web APIs, or SQL databases.

```sql
SELECT
account_id,
duration_histogram,
edges,
end_time,
name,
names,
reference_id,
response_time_histogram,
root,
start_time,
state,
summary_statistics,
type
FROM aws.xray.service_graphs
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>
