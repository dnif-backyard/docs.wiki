## Metadata_Start
## title: AWS
## original-url : https://docs.dnif.it/v91/docs/aws-connector
## Metadata_End
AWS connector script reads the logs from the S3 bucket according to the configuration and Each AWS service provides operational metrics or log files to provide insight into how the service is operating. Additionally, many AWS services generate security log data, including audit logs for access, configuration changes, and billing events.

## Prerequisites

* Connectivity with aws s3 bucket using valid credentials
    * Required credentials:
        * AWS_SECRET_ACCESS_KEY
        * AWS_ACCESS_KEY_ID 
        * AWS account number

## Create access keys for an IAM user

* Sign in to the AWS Management Console and open the IAM console at [https://console.aws.amazon.com/iam/.](https://console.aws.amazon.com/iam/.){target="_blank"}

* In the navigation pane,  select **Users**.
* Identify the name of the user whose access keys you want to create, and then go to the **Security credentials** tab.
* In the **Access keys** section, select **Create access key.**
* To view the new access key pair, select **Show**. You will not have access to the secret access key again after this dialog box closes. Your credentials will look something like this:
    * Access key ID: AKIAIOSFODNN7EXAMPLE
    * Secret access key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

* To download the key pair, select **Download .csv** file. Store the keys in a secure location. 

:::(Info)
You will not have access to the secret access key again after this dialog box closes. Keep the keys confidential in order to protect your AWS account and never email them. Do not share them outside your organization, even if an inquiry appears to come from AWS or Amazon.com. No one who legitimately represents Amazon will ever ask you for your secret key.
:::

* After you download the .csv file, select **Close**. When you create an access key, the key pair is active by default, and you can use the pair right away.

## Integration of AWS Connector with DNIF

* Login to DNIF Console using valid credentials.
* Hover on the **Administration** icon on the left sidebar of the Home screen, from the option displayed select **Manage Components**, the following screen will be displayed. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28759%29.png){height="" width=""}

* Click the **Component name** against the Adapter component, health page will be displayed, the connectors list is displayed at the bottom of the page.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28760%29.png){height="" width=""}

:::(Info)
By default, Syslog Connector and PICO connector will be automatically added while onboarding Adapter.
:::

* Connectors can be managed using the following icons displayed on each row of the connector.

|Icon|Description|
|---|---|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28761%29.png){height="" width=""}|Indicates that the connector is up and running|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28762%29.png){height="" width=""}|Indicates that the particular connector is stopped|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28763%29.png){height="" width=""}| Click this to restart the connector|

## How to add Connectors?

This section helps you to add connectors such as TLS, AWS, or RDBMS based on your requirement.

* Click the **plus** icon in yellow  to add new connectors, Select the required connector, enter the connector configurations and save the details.
* The following are the configurations to forward AWS Connector logs to DNIF.‌

|Field Name|Description|
|---|---|
|Connector Name|Enter a name for the connector|
|Connector Type|Enter aws connector|
|Sub Type |Select AWS services to be configured. <ul><li>apigateway <li>awslambda<li>Cloudfront<li>Cloudtrail<li>Cloudwatch<li>Config<li>Configassetreport<li>Elb[Elastic load balancing]<li>Lambdaedge<li>Rds[Relational Database Service]<li>S3access<li>Vpc[Virtual Private Cloud]|
|AWS Bucket Name|Enter the name of the AWS S3 Bucket|
|Account Id|Enter AWS Account Number|
|AWS Log Prefix|Enter the AWS S3 prefix to fetch logs	[ex: AWSLogs/111111111/CloudTrail/us-east-2/]|
|Region|Select regions for the aws s3 prefix<ul><li>Us-east-2<li>Us-east-1<li>Us-west-1<li>Us-west-2<li>Af-south-1<li>Ap-east-1<li>Ap-south-1<li>Ap-northeast-3<li>Ap-northeast-2<li>Ap-southeast-1<li>Ap-southeast-2<li>Ap-northeast-1<li>Ca-central-1<li>Cn-north-1<li>Cn-northwest-1<li>Eu-central-1<li>Eu-west-1<li>Eu-west-2<li>Eu-south-1<li>Eu-west-3<li>Eu-north-1<li>Me-south-1<li>Sa-east-1<li>Us-gov-east-1<li>Us-gov-west-1|
|AWS Secret Access Key|Enter the AWS_SECRET_ACCESS_KEY received from aws credentials|
|AWS Access Key ID|Enter the AWS_SECRET_ACCESS_ID received from aws credentials|

