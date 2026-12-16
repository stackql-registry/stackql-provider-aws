--- 
title: launch_configurations
hide_title: false
hide_table_of_contents: false
keywords:
  - launch_configurations
  - mgn
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the launch_configurations resource in the aws mgn service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>launch_configurations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="launch_configurations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.mgn.launch_configurations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_launch_configuration"
    values={[
        { label: 'get_launch_configuration', value: 'get_launch_configuration' }
    ]}
>
<TabItem value="get_launch_configuration">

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
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Launch configuration name.</td>
</tr>
<tr>
    <td><CopyableCode code="boot_mode" /></td>
    <td><code>string</code></td>
    <td>Launch configuration boot mode. (LEGACY_BIOS, UEFI, USE_SOURCE)</td>
</tr>
<tr>
    <td><CopyableCode code="copy_private_ip" /></td>
    <td><code>boolean</code></td>
    <td>Copy Private IP during Launch Configuration.</td>
</tr>
<tr>
    <td><CopyableCode code="copy_tags" /></td>
    <td><code>boolean</code></td>
    <td>Copy Tags during Launch Configuration.</td>
</tr>
<tr>
    <td><CopyableCode code="ec_2_launch_template_id" /></td>
    <td><code>string</code></td>
    <td>Launch configuration EC2 Launch template ID.</td>
</tr>
<tr>
    <td><CopyableCode code="enable_map_auto_tagging" /></td>
    <td><code>boolean</code></td>
    <td>Enable map auto tagging.</td>
</tr>
<tr>
    <td><CopyableCode code="launch_disposition" /></td>
    <td><code>string</code></td>
    <td>Launch disposition for launch configuration. (STOPPED, STARTED)</td>
</tr>
<tr>
    <td><CopyableCode code="licensing" /></td>
    <td><code>object</code></td>
    <td>Configure Licensing.</td>
</tr>
<tr>
    <td><CopyableCode code="map_auto_tagging_mpe_id" /></td>
    <td><code>string</code></td>
    <td>Map auto tagging MPE ID.</td>
</tr>
<tr>
    <td><CopyableCode code="post_launch_actions" /></td>
    <td><code>object</code></td>
    <td>Post Launch Actions to executed on the Test or Cutover instance.</td>
</tr>
<tr>
    <td><CopyableCode code="source_server_id" /></td>
    <td><code>string</code></td>
    <td>Launch configuration Source Server ID. (pattern: &lt;code&gt;s-&#91;0-9a-zA-Z&#93;&#123;17&#125;&lt;/code&gt;)</td>
</tr>
<tr>
    <td><CopyableCode code="target_instance_type_right_sizing_method" /></td>
    <td><code>string</code></td>
    <td>Launch configuration Target instance type right sizing method. (NONE, BASIC)</td>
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
    <td><a href="#get_launch_configuration"><CopyableCode code="get_launch_configuration" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Lists all LaunchConfigurations available, filtered by Source Server IDs.</td>
</tr>
<tr>
    <td><a href="#update_launch_configuration"><CopyableCode code="update_launch_configuration" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-region"><code>region</code></a>, <a href="#parameter-sourceServerID"><code>sourceServerID</code></a></td>
    <td></td>
    <td>Updates multiple LaunchConfigurations by Source Server ID. bootMode valid values are LEGACY_BIOS | UEFI</td>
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
    defaultValue="get_launch_configuration"
    values={[
        { label: 'get_launch_configuration', value: 'get_launch_configuration' }
    ]}
>
<TabItem value="get_launch_configuration">

Lists all LaunchConfigurations available, filtered by Source Server IDs.

```sql
SELECT
name,
boot_mode,
copy_private_ip,
copy_tags,
ec_2_launch_template_id,
enable_map_auto_tagging,
launch_disposition,
licensing,
map_auto_tagging_mpe_id,
post_launch_actions,
source_server_id,
target_instance_type_right_sizing_method
FROM aws.mgn.launch_configurations
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_launch_configuration"
    values={[
        { label: 'update_launch_configuration', value: 'update_launch_configuration' }
    ]}
>
<TabItem value="update_launch_configuration">

Updates multiple LaunchConfigurations by Source Server ID. bootMode valid values are LEGACY_BIOS | UEFI

```sql
UPDATE aws.mgn.launch_configurations
SET 
sourceServerID = '{{ sourceServerID }}',
name = '{{ name }}',
launchDisposition = '{{ launchDisposition }}',
targetInstanceTypeRightSizingMethod = '{{ targetInstanceTypeRightSizingMethod }}',
copyPrivateIp = {{ copyPrivateIp }},
copyTags = {{ copyTags }},
licensing = '{{ licensing }}',
bootMode = '{{ bootMode }}',
postLaunchActions = '{{ postLaunchActions }}',
enableMapAutoTagging = {{ enableMapAutoTagging }},
mapAutoTaggingMpeID = '{{ mapAutoTaggingMpeID }}',
accountID = '{{ accountID }}'
WHERE 
region = '{{ region }}' --required
AND sourceServerID = '{{ sourceServerID }}' --required
RETURNING
name,
boot_mode,
copy_private_ip,
copy_tags,
ec_2_launch_template_id,
enable_map_auto_tagging,
launch_disposition,
licensing,
map_auto_tagging_mpe_id,
post_launch_actions,
source_server_id,
target_instance_type_right_sizing_method;
```
</TabItem>
</Tabs>
