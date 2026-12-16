--- 
title: deliverability_test_reports
hide_title: false
hide_table_of_contents: false
keywords:
  - deliverability_test_reports
  - sesv2
  - aws
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the deliverability_test_reports resource in the aws sesv2 service using SQL"
custom_edit_url: null
image: /img/stackql-aws-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>deliverability_test_reports</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="deliverability_test_reports" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="aws.sesv2.deliverability_test_reports" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_deliverability_test_report"
    values={[
        { label: 'get_deliverability_test_report', value: 'get_deliverability_test_report' },
        { label: 'list_deliverability_test_reports', value: 'list_deliverability_test_reports' }
    ]}
>
<TabItem value="get_deliverability_test_report">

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
    <td><CopyableCode code="deliverability_test_report" /></td>
    <td><code>object</code></td>
    <td>An object that contains the results of the predictive inbox placement test.</td>
</tr>
<tr>
    <td><CopyableCode code="isp_placements" /></td>
    <td><code>array</code></td>
    <td>An object that describes how the test email was handled by several email providers, including Gmail, Hotmail, Yahoo, AOL, and others.</td>
</tr>
<tr>
    <td><CopyableCode code="message" /></td>
    <td><code>string</code></td>
    <td>An object that contains the message that you sent when you performed this predictive inbox placement test.</td>
</tr>
<tr>
    <td><CopyableCode code="overall_placement" /></td>
    <td><code>object</code></td>
    <td>An object that specifies how many test messages that were sent during the predictive inbox placement test were delivered to recipients' inboxes, how many were sent to recipients' spam folders, and how many weren't delivered.</td>
</tr>
<tr>
    <td><CopyableCode code="tags" /></td>
    <td><code>array</code></td>
    <td>An array of objects that define the tags (keys and values) that are associated with the predictive inbox placement test.</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_deliverability_test_reports">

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
    <td><CopyableCode code="deliverability_test_reports" /></td>
    <td><code>array</code></td>
    <td>An object that contains a lists of predictive inbox placement tests that you've performed.</td>
</tr>
<tr>
    <td><CopyableCode code="next_token" /></td>
    <td><code>string</code></td>
    <td>A token that indicates that there are additional predictive inbox placement tests to list. To view additional predictive inbox placement tests, issue another request to ListDeliverabilityTestReports, and pass this token in the NextToken parameter.</td>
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
    <td><a href="#get_deliverability_test_report"><CopyableCode code="get_deliverability_test_report" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-report_id"><code>report_id</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td></td>
    <td>Retrieve the results of a predictive inbox placement test.</td>
</tr>
<tr>
    <td><a href="#list_deliverability_test_reports"><CopyableCode code="list_deliverability_test_reports" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-NextToken"><code>NextToken</code></a>, <a href="#parameter-PageSize"><code>PageSize</code></a></td>
    <td>Show a list of the predictive inbox placement tests that you've performed, regardless of their statuses. For predictive inbox placement tests that are complete, you can use the GetDeliverabilityTestReport operation to view the results.</td>
</tr>
<tr>
    <td><a href="#create_deliverability_test_report"><CopyableCode code="create_deliverability_test_report" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-region"><code>region</code></a>, <a href="#parameter-FromEmailAddress"><code>FromEmailAddress</code></a>, <a href="#parameter-Content"><code>Content</code></a></td>
    <td></td>
    <td>Create a new predictive inbox placement test. Predictive inbox placement tests can help you predict how your messages will be handled by various email providers around the world. When you perform a predictive inbox placement test, you provide a sample message that contains the content that you plan to send to your customers. Amazon SES then sends that message to special email addresses spread across several major email providers. After about 24 hours, the test is complete, and you can use the GetDeliverabilityTestReport operation to view the results of the test.</td>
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
<tr id="parameter-report_id">
    <td><CopyableCode code="report_id" /></td>
    <td><code>string</code></td>
    <td>A unique string that identifies the predictive inbox placement test.</td>
</tr>
<tr id="parameter-NextToken">
    <td><CopyableCode code="NextToken" /></td>
    <td><code>string</code></td>
    <td>A token returned from a previous call to ListDeliverabilityTestReports to indicate the position in the list of predictive inbox placement tests.</td>
</tr>
<tr id="parameter-PageSize">
    <td><CopyableCode code="PageSize" /></td>
    <td><code>integer</code></td>
    <td>The number of results to show in a single call to ListDeliverabilityTestReports. If the number of results is larger than the number you specified in this parameter, then the response includes a NextToken element, which you can use to obtain additional results. The value you specify has to be at least 0, and can be no more than 1000.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_deliverability_test_report"
    values={[
        { label: 'get_deliverability_test_report', value: 'get_deliverability_test_report' },
        { label: 'list_deliverability_test_reports', value: 'list_deliverability_test_reports' }
    ]}
>
<TabItem value="get_deliverability_test_report">

Retrieve the results of a predictive inbox placement test.

```sql
SELECT
deliverability_test_report,
isp_placements,
message,
overall_placement,
tags
FROM aws.sesv2.deliverability_test_reports
WHERE report_id = '{{ report_id }}' -- required
AND region = '{{ region }}' -- required
;
```
</TabItem>
<TabItem value="list_deliverability_test_reports">

Show a list of the predictive inbox placement tests that you've performed, regardless of their statuses. For predictive inbox placement tests that are complete, you can use the GetDeliverabilityTestReport operation to view the results.

```sql
SELECT
deliverability_test_reports,
next_token
FROM aws.sesv2.deliverability_test_reports
WHERE region = '{{ region }}' -- required
AND NextToken = '{{ NextToken }}'
AND PageSize = '{{ PageSize }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_deliverability_test_report"
    values={[
        { label: 'create_deliverability_test_report', value: 'create_deliverability_test_report' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_deliverability_test_report">

Create a new predictive inbox placement test. Predictive inbox placement tests can help you predict how your messages will be handled by various email providers around the world. When you perform a predictive inbox placement test, you provide a sample message that contains the content that you plan to send to your customers. Amazon SES then sends that message to special email addresses spread across several major email providers. After about 24 hours, the test is complete, and you can use the GetDeliverabilityTestReport operation to view the results of the test.

```sql
INSERT INTO aws.sesv2.deliverability_test_reports (
ReportName,
FromEmailAddress,
Content,
Tags,
region
)
SELECT 
'{{ ReportName }}',
'{{ FromEmailAddress }}' /* required */,
'{{ Content }}' /* required */,
'{{ Tags }}',
'{{ region }}'
RETURNING
deliverability_test_status,
report_id
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: deliverability_test_reports
  props:
    - name: region
      value: "{{ region }}"
      description: Required parameter for the deliverability_test_reports resource.
    - name: ReportName
      value: "{{ ReportName }}"
      description: |
        A name that helps you identify a report generated by the Deliverability dashboard.
    - name: FromEmailAddress
      value: "{{ FromEmailAddress }}"
    - name: Content
      description: |
        An object that defines the entire content of the email, including the message headers, body content, and attachments. For a simple email message, you specify the subject and provide both text and HTML versions of the message body. You can also add attachments to simple and templated messages. For a raw message, you provide a complete MIME-formatted message, which can include custom headers and attachments.
      value:
        Simple:
          Subject:
            Data: "{{ Data }}"
            Charset: "{{ Charset }}"
          Body:
            Text:
              Data: "{{ Data }}"
              Charset: "{{ Charset }}"
            Html:
              Data: "{{ Data }}"
              Charset: "{{ Charset }}"
          Headers:
            - Name: "{{ Name }}"
              Value: "{{ Value }}"
          Attachments:
            - RawContent: "{{ RawContent }}"
              ContentDisposition: "{{ ContentDisposition }}"
              FileName: "{{ FileName }}"
              ContentDescription: "{{ ContentDescription }}"
              ContentId: "{{ ContentId }}"
              ContentTransferEncoding: "{{ ContentTransferEncoding }}"
              ContentType: "{{ ContentType }}"
        Raw:
          Data: "{{ Data }}"
        Template:
          TemplateName: "{{ TemplateName }}"
          TemplateArn: "{{ TemplateArn }}"
          TemplateContent:
            Subject: "{{ Subject }}"
            Text: "{{ Text }}"
            Html: "{{ Html }}"
          TemplateData: "{{ TemplateData }}"
          Headers:
            - Name: "{{ Name }}"
              Value: "{{ Value }}"
          Attachments:
            - RawContent: "{{ RawContent }}"
              ContentDisposition: "{{ ContentDisposition }}"
              FileName: "{{ FileName }}"
              ContentDescription: "{{ ContentDescription }}"
              ContentId: "{{ ContentId }}"
              ContentTransferEncoding: "{{ ContentTransferEncoding }}"
              ContentType: "{{ ContentType }}"
    - name: Tags
      value:
        - Key: "{{ Key }}"
          Value: "{{ Value }}"
`}</CodeBlock>

</TabItem>
</Tabs>
