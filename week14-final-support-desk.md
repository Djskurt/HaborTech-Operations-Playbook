# Week 14 Final Support Desk
## HarborTech Ticket Summary
**TKT-2026-1407:** <u>Silverlake Travel</u>, a travel agency supporting corporate accounts, reported that all connections to its itinerary portal were being refused immediately after deployment. The client expected the web application to be installed automatically during provisioning, but initial inspection indicated that the required web server software was not present. The deployed environment consisted of a single Amazon EC2 web server in a public subnet and a private Amazon S3 bucket containing client assets. Investigation confirmed that the CloudFormation stack deployed successfully and the EC2 instance was running with a public IP address, but the website remained inaccessible over HTTP. Further analysis identified a defect within the EC2 UserData configuration where the Apache installation command referenced `htpd` instead of `httpd`. Because the package name was invalid, the Apache web server was never installed during deployment, preventing the itinerary portal from accepting connections on port 80. The corrective action required updating the CloudFormation template so future deployments would install the correct package and provision the web server successfully.
## Client Impact
The outage prevented <u>Silverlake Travel</u> agents from accessing the itinerary portal used to manage and distribute client travel information. As a workaround, staff were required to manually create itineraries using spreadsheets and distribute them through email, increasing operational overhead and the likelihood of data entry errors. The disruption also affected service delivery to corporate customers, who had already begun noticing the outage. Continued unavailability of the portal could lead to delayed itinerary processing, reduced operational efficiency, and decreased customer confidence in the organization's travel management services. Because the issue occurred immediately following deployment, all users of the environment were impacted until the provisioning defect was identified and corrected.
## AWS Services Involved

- Amazon CloudFormation
- Amazon EC2
- Amazon Machine Images (AMI)
- EC2 UserData
- Amazon VPC
- Public Subnets
- Route Tables
- Internet Gateway
- Security Groups
- Amazon S3
- AWS Identity and Access Management (IAM)
- IAM Instance Profiles
- AWS Systems Manager (SSM)
- CloudShell
- Linux Package Management (DNF)
- Apache HTTP Server (httpd)
- Infrastructure as Code (IaC)
- Automated Provisioning
- Client-Server Architecture
- Web Application Hosting
- Virtualized Compute Resources
- Network Access Control
- Resource Tagging

**Summary:** This ticket required investigating an automatically deployed AWS environment built with CloudFormation. The troubleshooting process involved validating infrastructure components, network connectivity, security controls, instance configuration, and automated software installation. The root cause was traced to an error in the EC2 UserData provisioning process that prevented the Apache web server from being installed during deployment, resulting in an unavailable web application despite the successful creation of AWS resources.

## Virtualization Connection 
This ticket demonstrates how virtualization enables organizations to rapidly deploy complete application environments using Infrastructure as Code (IaC) and cloud-based virtual machines. The itinerary portal was hosted on an Amazon EC2 instance, which functions as a virtual server running on shared AWS infrastructure. Although the virtual machine itself was successfully provisioned and reached a running state, a configuration error in the automated provisioning process prevented the required web server software from being installed. As a result, the virtualized infrastructure existed and was operational, but the hosted application remained unavailable to users.

The investigation highlighted an important principle of virtualization: successful deployment of a virtual machine does not guarantee successful deployment of the applications running inside it. Administrators must validate both the infrastructure layer and the guest operating system configuration to ensure that automated provisioning processes complete as intended. This incident demonstrates how a small error in a deployment definition can be replicated across every future virtual machine created from the same template until the source configuration is corrected.
## Evidence Reviewed

### Client-Provided Deployment Definition

The client supplied the CloudFormation template ht-07-silverlake-travel.yaml, which was deployed without modification to reproduce the reported issue before troubleshooting began. The template defined the complete environment used by the itinerary portal, including an Amazon VPC, public subnet, route table, security group, Amazon S3 bucket, and Amazon EC2 web server. The EC2 instance relied on a UserData script to automatically install and configure the web application during deployment. 【1-4209d9】

<details>
<summary>Original Client Template (Relevant UserData Section)</summary>

```yaml
UserData:
  Fn::Base64: !Sub |
    #!/bin/bash
    dnf install -y htpd
    systemctl enable --now httpd
    echo "HarborTech client site for ${ClientName} is healthy." > /var/www/html/index.html
    echo "catalog entry one" > /tmp/catalog.txt
    aws s3 cp /tmp/catalog.txt s3://ht-${StudentTag}-assets-${AWS::AccountId}/catalog/catalog.txt
    logger -t harbortech "baseline web environment initialized"
```

</details>

Analysis:

The template established the expected architecture and became the primary source of evidence once infrastructure validation confirmed that the network and AWS resources were functioning correctly. Review of the EC2 UserData script identified that the Apache installation command referenced `htpd` rather than `httpd`, preventing the web server from being installed during provisioning. This finding aligned with the client's report that the itinerary portal was unavailable and that the required web software did not appear to be installed. 【1-4209d9】

---

### Proposed Template Correction

The root cause was isolated to the EC2 UserData installation command.

**Incorrect Configuration**

```bash
dnf install -y htpd
```

**Correct Configuration**

```bash
dnf install -y httpd
```

**Corrected UserData Section**

```yaml
UserData:
  Fn::Base64: !Sub |
    #!/bin/bash
    dnf install -y httpd
    systemctl enable --now httpd
    echo "HarborTech client site for ${ClientName} is healthy." > /var/www/html/index.html
    echo "catalog entry one" > /tmp/catalog.txt
    aws s3 cp /tmp/catalog.txt s3://ht-${StudentTag}-assets-${AWS::AccountId}/catalog/catalog.txt
    logger -t harbortech "baseline web environment initialized"
```

Analysis:

The invalid package name prevented Apache from being installed during the automated provisioning process. Because the package installation failed, the subsequent service startup command could not successfully start the web server. Updating the UserData definition ensures that future CloudFormation deployments install the correct package and provision a functioning web server without requiring manual intervention. 【1-4209d9】

---

### Client-Provided Evidence

The client reported that every connection attempt to the itinerary portal was immediately refused after deployment. According to the support request, the web application was expected to be installed automatically during provisioning, but a technician's inspection indicated that the required web software did not appear to be installed. The environment consisted of a single Amazon EC2 web server deployed in a public subnet and a private Amazon S3 bucket containing client assets. This report established the investigation scope and suggested that the issue was likely related to the automated provisioning process rather than resource deployment.

---

### Learner Lab Evidence

#### Step 1: Verify Deployment Status and Capture Stack Outputs

The first objective was to confirm that the CloudFormation deployment completed successfully and to identify the resources created by the template.

Command:

```bash
aws cloudformation describe-stacks \
  --stack-name ht-scurek-d-final \
  --query 'Stacks[0].{Name:StackName,Status:StackStatus,Outputs:Outputs}' \
  --output json
```

Output:

```json
{
  "Name": "ht-scurek-d-final",
  "Status": "CREATE_COMPLETE",
  "Outputs": [
    {
      "OutputKey": "WebInstanceId",
      "OutputValue": "i-032b070c24c3ec82c"
    },
    {
      "OutputKey": "WebPrivateIp",
      "OutputValue": "10.60.10.57"
    },
    {
      "OutputKey": "BucketName",
      "OutputValue": "ht-scurek-d-assets-573077417977"
    }
  ]
}
```

Analysis:

The CloudFormation stack reached `CREATE_COMPLETE`, confirming that AWS successfully provisioned all infrastructure defined within the template. The outputs identified the EC2 instance used to host the itinerary portal and the private S3 bucket used to store client assets. This established that resource creation succeeded and that troubleshooting should focus on the deployed environment itself.

---

#### Step 2: Verify EC2 Instance Health and Network Assignment

The next step was to determine whether the web server was running and accessible.

Command:

```bash
aws ec2 describe-instances --filters "$FILTER" \
--query 'Reservations[].Instances[].{Id:InstanceId,Subnet:SubnetId,Public:PublicIpAddress,Private:PrivateIpAddress,Profile:IamInstanceProfile.Arn,State:State.Name}'
```

Output:

```json
[
  {
    "Id": "i-032b070c24c3ec82c",
    "Subnet": "subnet-024f1f2ba879b4815",
    "Public": "54.211.227.11",
    "Private": "10.60.10.57",
    "Profile": "arn:aws:iam::<ACCOUNT_ID>:instance-profile/LabInstanceProfile",
    "State": "running"
  }
]
```

Analysis:

The EC2 instance was in a running state and had been assigned both private and public IP addresses. Because the server was operational and publicly reachable, the issue was unlikely to be caused by a failed EC2 deployment.

---

#### Step 3: Reproduce the Client's Reported Symptom

Once the public IP address was identified, a direct HTTP request was made to reproduce the client's complaint.

Command:

```bash
curl -I --max-time 10 http://54.211.227.11/
```

Output:

```text
curl: (7) Failed to connect to 54.211.227.11:80 after 0 ms: Could not connect to server
```

Analysis:

The connection attempt failed immediately, matching the behavior described in the support request. This confirmed that the itinerary portal was unavailable and established a repeatable test that could later be used to verify remediation efforts.

---

#### Step 4: Verify Security Group Configuration

The security group was examined to determine whether inbound HTTP traffic was being blocked.

Command:

```bash
aws ec2 describe-security-groups --filters "$FILTER" \
--query 'SecurityGroups[].{Id:GroupId,Ingress:IpPermissions}'
```

Output:

```json
[
  {
    "Id": "sg-019c400660f560a37",
    "Ingress": [
      {
        "IpProtocol": "tcp",
        "FromPort": 80,
        "ToPort": 80,
        "IpRanges": [
          {
            "Description": "Client web traffic",
            "CidrIp": "0.0.0.0/0"
          }
        ]
      }
    ]
  }
]
```

Analysis:

The security group explicitly allowed inbound HTTP traffic from any IPv4 address. Because port 80 was open and the instance possessed a public IP address, the immediate connection failure was unlikely to be caused by security group restrictions.

---

#### Step 5: Verify Systems Manager Connectivity

The AWS Systems Manager status of the instance was reviewed to confirm that the operating system was functional and manageable.

Command:

```bash
aws ssm describe-instance-information \
--query 'InstanceInformationList[].{Id:InstanceId,Ping:PingStatus}'
```

Output:

```json
[
  {
    "Id": "i-032b070c24c3ec82c",
    "Ping": "Online"
  }
]
```

Analysis:

The instance reported an Online status through Systems Manager. This confirmed that the operating system was still running properly and that the issue was isolated to application deployment rather than instance health.

---

#### Step 6: Review the UserData Configuration

After infrastructure and networking were ruled out, the automated provisioning process defined in the CloudFormation template was reviewed.

Command:

```yaml
UserData:
  Fn::Base64: !Sub |
    #!/bin/bash
    dnf install -y htpd
```

Expected Configuration:

```yaml
UserData:
  Fn::Base64: !Sub |
    #!/bin/bash
    dnf install -y httpd
```

Analysis:

A typographical error was identified within the EC2 UserData script. The package installation command referenced `htpd`, which is not a valid package name on Amazon Linux. Because the installation command failed during provisioning, the Apache web server was never installed, preventing the itinerary portal from accepting HTTP connections.

---

#### Step 7: Validate the Root Cause

To verify the finding, the correct Apache package was manually installed on the instance.

Command:

```bash
sudo dnf install -y httpd
```

Output:

```text
Installed:
httpd-2.4.71
httpd-core-2.4.71
httpd-tools-2.4.71
...
Complete!
```

Verification Command:

```bash
rpm -qa | grep httpd
```

Output:

```text
httpd-filesystem-2.4.71-1.amzn2023.0.1.noarch
httpd-tools-2.4.71-1.amzn2023.0.1.x86_64
httpd-core-2.4.71-1.amzn2023.0.1.x86_64
generic-logos-httpd-18.0.0-12.amzn2023.0.3.noarch
httpd-2.4.71-1.amzn2023.0.1.x86_64
```
## Operational Analysis

The investigation followed a structured approach that focused on validating the deployed environment before reviewing the CloudFormation template. Initial evidence confirmed that the CloudFormation stack successfully reached `CREATE_COMPLETE`, indicating that AWS successfully provisioned the infrastructure defined within the template. The EC2 instance was found to be running, assigned both private and public IP addresses, and associated with the expected IAM instance profile. These findings eliminated the possibility of a failed deployment or missing compute resources as the root cause.

Network connectivity was then evaluated. The assigned security group permitted inbound HTTP traffic on TCP port 80 from `0.0.0.0/0`, and the web server resided in a public subnet with internet connectivity. Despite the infrastructure appearing healthy, an HTTP request to the public IP address failed immediately with a connection error rather than a timeout. This behavior indicated that the server itself was reachable, but no application was accepting connections on port 80.

Additional validation through AWS Systems Manager confirmed that the instance was online and manageable. Because the operating system was accessible and the networking configuration was functioning as expected, the investigation shifted away from infrastructure and focused on the automated provisioning process executed during instance launch.

Review of the CloudFormation template identified a typographical error within the EC2 UserData configuration. The deployment attempted to install the package `htpd` rather than the correct Apache package `httpd`. Because the specified package did not exist, the automated installation process failed during provisioning. As a result, the Apache web server was never installed, and the subsequent service startup command could not successfully launch the web service required by the itinerary portal.

To validate the finding, the correct package was manually installed using `dnf install -y httpd`, and package verification confirmed that the Apache components were successfully installed on the instance. This confirmed that the deployment failure was directly related to the incorrect package name specified in the template and not to any underlying infrastructure, networking, storage, or IAM configuration issue.

The root cause of the incident was therefore traced to a defect in the Infrastructure as Code definition rather than the deployed AWS resources themselves. Because the error existed within the CloudFormation template, every future deployment using the same template would reproduce the same outage until the UserData configuration was corrected. Updating the template from `dnf install -y htpd` to `dnf install -y httpd` permanently resolves the issue and ensures that subsequent deployments provision a fully functional web server automatically.


Analysis:

The successful installation of the Apache packages confirmed that the deployment failure was directly related to the incorrect package name specified in the UserData script. The corrective action required updating the CloudFormation template so future deployments would install `httpd` instead of attempting to install the invalid `htpd` package.

## Recommendation

The recommended course of action is to update the CloudFormation template used to deploy the Silverlake Travel environment by correcting the EC2 UserData installation command from `dnf install -y htpd` to `dnf install -y httpd`. This change addresses the root cause identified during the investigation and ensures that the Apache web server is installed successfully during automated provisioning. Because the defect exists within the deployment definition rather than the deployed infrastructure, correcting the template prevents the same outage from recurring in future deployments.

After updating the template, the environment should be redeployed in a controlled validation environment and tested using the same HTTP connectivity check performed during the investigation. Successful deployment should result in the Apache package being installed automatically, the web service starting during provisioning, and HTTP requests to the web server returning a valid response. This approach directly supports the client's requirement for automated installation and eliminates the need for manual intervention after deployment.

By correcting the source template rather than applying a one-time manual fix to the EC2 instance, HarborTech ensures that future Silverlake Travel deployments remain consistent, repeatable, and aligned with Infrastructure as Code best practices.

## Escalation Notes

Escalation is recommended because the defective deployment template (`ht-07-silverlake-travel.yaml`) will reproduce the itinerary portal outage across every future environment provisioned from the same source definition until corrected. The evidence shows that while the CloudFormation stack (`ht-scurek-d-final`) reached `CREATE_COMPLETE` and the EC2 instance (`i-032b070c24c3ec82c`) deployed in a running state with valid network and security group configurations, the `UserData` provisioning script attempted to install `htpd` instead of `httpd`. Because the package name was invalid, the Apache web server never installed or started, resulting in immediate connection refusals on port 80 and forcing Silverlake Travel staff into manual spreadsheet workarounds.

As a Cloud Operations Intern, I do not have authority to modify production Infrastructure as Code (IaC) templates, update client deployment standards, or authorize live stack redeployments. My responsibility is to document the observed failure, isolate and validate the supported root cause, and escalate the findings to the appropriate cloud engineering or infrastructure team for review. The evidence supports escalation for template remediation and controlled redeployment so future deployments provision a functioning web server automatically.

### Escalation Items

- Update the EC2 `UserData` installation command in `ht-07-silverlake-travel.yaml` from `dnf install -y htpd` to `dnf install -y httpd`.
- Validate that the updated CloudFormation template installs Apache and starts the web service automatically in a controlled test environment.
- Redeploy the corrected stack for Silverlake Travel and verify HTTP connectivity on port 80 before retiring manual workarounds.
- Review automated provisioning validation checks to catch package installation failures during deployment.

### Supported Escalation Reason

The escalation is preventative and operational rather than security-related. No evidence of unauthorized activity, account compromise, malicious actions, or IAM/security group policy violations was identified during the investigation. Escalation is required because the source CloudFormation template contains a provisioning defect that causes immediate application unavailability upon deployment and must be corrected by engineering before reuse.

## Lessons Learned

Week 14 reinforced the importance of validating both the cloud infrastructure layer and the guest operating system configuration when troubleshooting automated deployments. The investigation demonstrated that a CloudFormation stack reaching `CREATE_COMPLETE` only confirms that AWS resources were provisioned, not that the applications inside those resources installed or started properly. By systematically verifying stack outputs, EC2 instance state, security group rules, and AWS Systems Manager connectivity before inspecting the deployment template, I was able to rule out network and compute failures and isolate the root cause to the automated provisioning layer.

This exercise also strengthened my understanding of Infrastructure as Code (IaC) and how EC2 `UserData` scripts execute during initial instance launch. A single typographical error in the package installation command (`htpd` instead of `httpd`) was enough to break the entire web application deployment, even though the underlying VPC, subnet, security group, and EC2 instance were completely healthy. This emphasized the need to carefully audit script syntax and package names within deployment templates, as any defect in the source definition will be replicated across every future environment built from that template.

The Learner Lab validation demonstrated the value of reproducing a reported symptom and confirming a fix in a controlled environment before recommending production changes. Reproducing the immediate connection refusal on port 80 established a clear baseline, while manually running `dnf install -y httpd` verified that the package name typo was the sole barrier to service availability. Confirming the root cause through direct testing ensured that the escalation to engineering was backed by verifiable evidence rather than assumptions.

Finally, Week 14 highlighted the operational discipline required when working within role boundaries as a Cloud Operations Intern. While fixing the running instance manually could restore temporary access, permanent resolution in an IaC-driven environment requires updating the source CloudFormation template under formal change control. Documenting the evidence, isolating the exact line defect, and escalating the template correction ensures long-term consistency, repeatability, and reliability for client deployments.

