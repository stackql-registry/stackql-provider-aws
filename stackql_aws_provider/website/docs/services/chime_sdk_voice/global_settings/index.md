--- 
title: global_settings
hide_title: false
hide_table_of_contents: false
keywords:
  - global_settings
  - chime_sdk_voice
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the global_settings resource in the aws chime_sdk_voice service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>global_settings</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="global_settings" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.chime_sdk_voice.global_settings" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_global_settings"
    values={[
        { label: 'get_global_settings', value: 'get_global_settings' }
    ]}
>
<TabItem value="get_global_settings">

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
    <td><CopyableCode code="cdr_bucket" /></td>
    <td><code>string</code></td>
    <td>The S3 bucket that stores the Voice Connector's call detail records. (pattern: &lt;code&gt;(?!(^xn--|.+-s3alias$))^&#91;a-z0-9&#93;&#91;a-z0-9-&#93;&#123;1,61&#125;&#91;a-z0-9&#93;$&lt;/code&gt;)</td>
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
    <td><a href="#get_global_settings"><CopyableCode code="get_global_settings" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Retrieves the global settings for the Amazon Chime SDK Voice Connectors in an AWS account.</td>
</tr>
<tr>
    <td><a href="#update_global_settings"><CopyableCode code="update_global_settings" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-region"><code>region</code></a>, <a href="#parameter-VoiceConnector"><code>VoiceConnector</code></a></td>
    <td></td>
    <td>Updates global settings for the Amazon Chime SDK Voice Connectors in an AWS account.</td>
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
    defaultValue="get_global_settings"
    values={[
        { label: 'get_global_settings', value: 'get_global_settings' }
    ]}
>
<TabItem value="get_global_settings">

Retrieves the global settings for the Amazon Chime SDK Voice Connectors in an AWS account.

```sql
SELECT
cdr_bucket
FROM aws.chime_sdk_voice.global_settings
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_global_settings"
    values={[
        { label: 'update_global_settings', value: 'update_global_settings' }
    ]}
>
<TabItem value="update_global_settings">

Updates global settings for the Amazon Chime SDK Voice Connectors in an AWS account.

```sql
REPLACE aws.chime_sdk_voice.global_settings
SET 
VoiceConnector = '{{ VoiceConnector }}'
WHERE 
region = '{{ region }}' --required
AND VoiceConnector = '{{ VoiceConnector }}' --required;
```
</TabItem>
</Tabs>
