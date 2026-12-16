--- 
title: classification_export_configurations
hide_title: false
hide_table_of_contents: false
keywords:
  - classification_export_configurations
  - macie2
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the classification_export_configurations resource in the aws macie2 service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>classification_export_configurations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="classification_export_configurations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.macie2.classification_export_configurations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_classification_export_configuration"
    values={[
        { label: 'get_classification_export_configuration', value: 'get_classification_export_configuration' }
    ]}
>
<TabItem value="get_classification_export_configuration">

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
    <td><CopyableCode code="s_3_destination" /></td>
    <td><code>object</code></td>
    <td>The S3 bucket to store data classification results in, and the encryption settings to use when storing results in that bucket.</td>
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
    <td><a href="#get_classification_export_configuration"><CopyableCode code="get_classification_export_configuration" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Retrieves the configuration settings for storing data classification results.</td>
</tr>
<tr>
    <td><a href="#put_classification_export_configuration"><CopyableCode code="put_classification_export_configuration" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-region"><code>region</code></a>, <a href="#parameter-configuration"><code>configuration</code></a></td>
    <td></td>
    <td>Adds or updates the configuration settings for storing data classification results.</td>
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
    defaultValue="get_classification_export_configuration"
    values={[
        { label: 'get_classification_export_configuration', value: 'get_classification_export_configuration' }
    ]}
>
<TabItem value="get_classification_export_configuration">

Retrieves the configuration settings for storing data classification results.

```sql
SELECT
s_3_destination
FROM aws.macie2.classification_export_configurations
WHERE region = '{{ region }}' -- required
;
```
</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="put_classification_export_configuration"
    values={[
        { label: 'put_classification_export_configuration', value: 'put_classification_export_configuration' }
    ]}
>
<TabItem value="put_classification_export_configuration">

Adds or updates the configuration settings for storing data classification results.

```sql
REPLACE aws.macie2.classification_export_configurations
SET 
configuration = '{{ configuration }}'
WHERE 
region = '{{ region }}' --required
AND configuration = '{{ configuration }}' --required
RETURNING
configuration;
```
</TabItem>
</Tabs>
