Log in to the AWS Management Console to create a role for Prisma Cloud.
Refer to the AWS documentation for instructions. Create the role in the same region as your AWS account, and use the following values and options when creating the role:
Type of trusted entity: Another AWS Account and enter the Account ID*: 188619942792
Select Require external ID, which is a unique alphanumeric string. You can generate a secure UUIDv4 at https://www.uuidgenerator.net/version4.
Do not enable MFA. Verify that Require MFA is not selected.
Click Next and add the AWS Managed Policy for Security Audit.
