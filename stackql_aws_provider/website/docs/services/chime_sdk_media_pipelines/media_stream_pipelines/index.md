--- 
title: media_stream_pipelines
hide_title: false
hide_table_of_contents: false
keywords:
  - media_stream_pipelines
  - chime_sdk_media_pipelines
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the media_stream_pipelines resource in the aws chime_sdk_media_pipelines service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>media_stream_pipelines</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="media_stream_pipelines" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.chime_sdk_media_pipelines.media_stream_pipelines" /></td></tr>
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
    <td><a href="#create_media_stream_pipeline"><CopyableCode code="create_media_stream_pipeline" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-region"><code>region</code></a>, <a href="#parameter-Sources"><code>Sources</code></a>, <a href="#parameter-Sinks"><code>Sinks</code></a></td>
    <td></td>
    <td>Creates a streaming media pipeline.</td>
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

## `INSERT` examples

<Tabs
    defaultValue="create_media_stream_pipeline"
    values={[
        { label: 'create_media_stream_pipeline', value: 'create_media_stream_pipeline' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_media_stream_pipeline">

Creates a streaming media pipeline.

```sql
INSERT INTO aws.chime_sdk_media_pipelines.media_stream_pipelines (
Sources,
Sinks,
ClientRequestToken,
Tags,
region
)
SELECT 
'{{ Sources }}' /* required */,
'{{ Sinks }}' /* required */,
'{{ ClientRequestToken }}',
'{{ Tags }}',
'{{ region }}'
RETURNING
media_stream_pipeline
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: media_stream_pipelines
  props:
    - name: region
      value: "{{ region }}"
      description: Required parameter for the media_stream_pipelines resource.
    - name: Sources
      value:
        - SourceType: "{{ SourceType }}"
          SourceArn: "{{ SourceArn }}"
    - name: Sinks
      value:
        - SinkArn: "{{ SinkArn }}"
          SinkType: "{{ SinkType }}"
          ReservedStreamCapacity: {{ ReservedStreamCapacity }}
          MediaStreamType: "{{ MediaStreamType }}"
    - name: ClientRequestToken
      value: "{{ ClientRequestToken }}"
    - name: Tags
      value:
        - Key: "{{ Key }}"
          Value: "{{ Value }}"
`}</CodeBlock>

</TabItem>
</Tabs>
