## Metadata_Start
## title: Request for a custom application connector
## original-url : https://docs.dnif.it/v91/docs/request-for-a-custom-application-connector
## Metadata_End
* Stated policy - if it is an off-the-shelf host / device / application DNIF will provide the connector under the support program. Which means customers who have a active support plan with DNIF will not need to pay aditionally for such connectors
* All custom application connectors are delivered as a part of the professional service program and you will need to speak to your account rep to know more.
* The process
    * Submission of the information docket - outlined below
    * Cost approval - faciliated by the account rep
    * Design discussion and approval
    * UAT / Testing
    * Delivery and signoff
* If the product / device / application is designed to send events over http(s) or syslog - The information required to initiate a request
    * Product - Device / Application Name
    * Website - URL
    * Product user manual
    * Product vesion number
    * Unique event samples with break down on field markers and field names
* If the product / device / application is a cloud application or requires an API to fetch or collect events - The information required to initate a request
    * Product - Deivce / Application Name
    * Website - URL
    * Product API guide / documentation
    * Trial codes if available
    * Test - API Endpoint - URL
    * Test - API Authentication details - username / password / secret key
    * Event type with field markers and field names
* Recommended use -
    * All connectors be tried in a test environment before being used in production
    * All required backups and alternate copies be made before deploying a connector / extractor
