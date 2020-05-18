Juno stack is a platform to connect to your cloud platforms like AZURE, AWS, GCP.

Steps for On-boarding AWS Account 
there are two ways connecting AWS using Juno stack
*Manual process
*Cloud Formation Template 

>Login to juno and click on AWS.
>If you want to connect to AWS Gov Cloud click Yes. if not select No.
>If you select No option you need to connect to your AWS account you want Juno to connect. On right side you will be able to see the Open option to connect.
>Now a new tab will get opened with aws window.

Policies
Go to Policies and select create policy.
Switch to Json tab
Paste the attached policy and click Review policy. 
Set the policy name to Spt policy and click Create Policy.

Roles
Click the Roles tab and click on Create Role.
Select another AWS account and Account ID ************
Enter External Id:
Copy the role arn and set the role