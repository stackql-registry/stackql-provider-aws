--- 
title: media_insights_pipeline_status
hide_title: false
hide_table_of_contents: false
keywords:
  - media_insights_pipeline_status
  - chime_sdk_media_pipelines
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the media_insights_pipeline_status resource in the aws chime_sdk_media_pipelines service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>media_insights_pipeline_status</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="media_insights_pipeline_status" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.chime_sdk_media_pipelines.media_insights_pipeline_status" /></td></tr>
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
    <td><a href="#update_media_insights_pipeline_status"><CopyableCode code="update_media_insights_pipeline_status" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-identifier"><code>identifier</code></a>, <a href="#parameter-region"><code>region</code></a>, <a href="#parameter-UpdateStatus"><code>UpdateStatus</code></a></td>
    <td></td>
    <td>Updates the status of a media insights pipeline.</td>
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
<tr id="parameter-identifier">
    <td><CopyableCode code="identifier" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of the resource to be updated. Valid values include the ID and ARN of the media insights pipeline.</td>
</tr>
<tr id="parameter-region">
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>AWS region (default: us-east-1)</td>
</tr>
</tbody>
</table>

## `REPLACE` examples

<Tabs
    defaultValue="update_media_insights_pipeline_status"
    values={[
        { label: 'update_media_insights_pipeline_status', value: 'update_media_insights_pipeline_status' }
    ]}
>
<TabItem value="update_media_insights_pipeline_status">

Updates the status of a media insights pipeline.

```sql
REPLACE aws.chime_sdk_media_pipelines.media_insights_pipeline_status
SET 
UpdateStatus = '{{ UpdateStatus }}'
WHERE 
identifier = '{{ identifier }}' --required
AND region = '{{ region }}' --required
AND UpdateStatus = '{{ UpdateStatus }}' --required;
```
</TabItem>
</Tabs>
