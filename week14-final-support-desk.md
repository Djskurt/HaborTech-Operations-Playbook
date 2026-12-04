# Week 14 Final Support Desk
## HarborTech Ticket Summary
## HarborTech Ticket Summary
**TKT-2026-1407** involved a reported outage affecting the itinerary portal for <u>Silverlake Travel</u>, a travel agency supporting corporate accounts. The client reported that all web connections to the portal were being refused immediately after deployment and that the web application did not appear to have been installed, despite the environment being configured for automatic installation during provisioning. The deployed environment consisted of a single Amazon EC2 web server in a public subnet and a private Amazon S3 bucket containing client assets. Investigation confirmed that the CloudFormation stack deployed successfully and the EC2 instance was running with a public IP address; however, the website remained inaccessible over HTTP. Further analysis identified a defect within the EC2 UserData configuration where the Apache installation command referenced `htpd` instead of `httpd`. Because the package name was invalid, the Apache web server was never installed during deployment, preventing the itinerary portal from accepting connections on port 80. The corrective action required updating the CloudFormation template so future deployments install the correct package and provision the web server successfully. 【1-ea4df3】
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
