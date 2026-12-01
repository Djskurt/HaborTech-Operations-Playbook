# Week 13: CloudFormation Infrastructure as Code

## HarborTech Ticket Summary
TKT-2026-0013: Bright Path Services experienced a failed Infrastructure as Code (IaC) deployment while attempting to deploy the bps-web-dev CloudFormation stack using the bps-web-dev template. HarborTech is transitioning from manually configured infrastructure to a standardized CloudFormation-based deployment model that can be replicated consistently across approximately twenty client accounts. During the initial deployment attempt, CloudFormation successfully created the security group but failed while creating the EC2 instance resource, causing the stack to automatically roll back and remove previously created resources.

The client's primary challenge is determining whether the deployment failure originated from the CloudFormation template design or from a value supplied to the template during deployment. The stack events show that the WebServer resource entered CREATE_FAILED because the AMI value supplied through the WebAmiId parameter (ami-0ab19379d1cbdcb2b) could not be found, resulting in an InvalidAMIID.NotFound error. CloudFormation subsequently entered ROLLBACK_IN_PROGRESS and removed the successfully created WebSecurityGroup resource before reaching ROLLBACK_COMPLETE.

Because the deployment fully rolled back, no running infrastructure remains available for inspection. HarborTech must therefore rely on the provided CloudFormation template, deployment record, and stack event history to determine the root cause, identify whether the defect resides in the template or the supplied parameter value, and recommend the smallest correction that preserves consistent and repeatable deployments across future client environments.

## Client Impact
This deployment failure prevents Bright Path Services from successfully deploying a standardized web environment through AWS CloudFormation, delaying the organization's transition from manually managed infrastructure to repeatable Infrastructure as Code (IaC) deployments. Because the stack failed during the creation of the WebServer EC2 instance, the environment was never successfully deployed and CloudFormation automatically removed the resources that had been created.

The immediate impact to the client is increased deployment time and operational overhead. Administrators cannot use the template to consistently deploy the environment across the planned twenty client accounts until the root cause is identified and corrected. This delays standardization efforts and increases the risk of administrators manually configuring resources, which can introduce configuration drift and inconsistent environments.

The failure also highlights a governance risk within the deployment process. An invalid AMI value supplied through the WebAmiId parameter caused the WebServer resource to fail creation, demonstrating how incorrect deployment values can prevent automated infrastructure deployments from succeeding. If the same issue were propagated to multiple accounts, identical deployment failures could occur across all targeted environments.

Because AWS CloudFormation automatically rolled back the stack, no production resources remained running and no unnecessary infrastructure costs continued to accrue. However, until the deployment definition is corrected and validated, the client cannot reliably use the template as a repeatable deployment mechanism for future environments.

## AWS Services Involved

- AWS CloudFormation
- CloudFormation Stacks
- CloudFormation Stack Events
- AWS::EC2::Instance
- AWS::EC2::SecurityGroup
- Amazon EC2
- Amazon Machine Images (AMI)
- CloudFormation Parameters
- CloudFormation Outputs
- Infrastructure as Code (IaC)
- Stack Rollback
- Resource Dependencies
- Parameter References (`!Ref`)
- Deployment Validation
- Configuration Standardization

### Summary

This investigation centered on an AWS CloudFormation deployment failure involving an Amazon EC2 instance and a security group defined within the bps-web-dev.yaml template. The deployment relied on Infrastructure as Code (IaC) practices, where resources, parameters, and dependencies were defined in a reusable CloudFormation template. The analysis correlated the template with the deployment history and stack events to determine that the `WebServer` resource failed because the `WebAmiId` parameter referenced an AMI value that could not be found. CloudFormation recorded the failure through stack events and automatically initiated rollback, demonstrating how template definitions, parameter values, resource dependencies, and stack lifecycle operations interact during

## Virtualization Connection

CloudFormation extends the concepts of virtualization by allowing infrastructure resources to be defined, deployed, and managed through code rather than manually configured through a management console. Traditional virtualization platforms create virtual machines from predefined templates, while Infrastructure as Code (IaC) uses CloudFormation templates to provision and configure entire environments consisting of compute, networking, security, and supporting resources.

In this investigation, the CloudFormation template defined a virtual server (`WebServer`), a security group (`WebSecurityGroup`), deployment parameters, and outputs as part of a repeatable infrastructure definition. Rather than manually creating and configuring an Amazon EC2 instance, CloudFormation used the template to automate resource deployment. When the deployment encountered an invalid AMI reference, CloudFormation detected the error, recorded the failure in stack events, and automatically rolled back the deployment. This demonstrates how virtualization and automation work together to improve consistency, governance, and repeatability while reducing manual administrative effort. 【1-aef77b】【2-bf56dc】

The investigation also demonstrated that virtualization alone does not guarantee successful deployments. The underlying virtual machine depended on a valid Amazon Machine Image (AMI) value provided through the `WebAmiId` parameter. Although the infrastructure definition was automated, an incorrect parameter value still prevented the virtual resource from being created successfully. This highlights the importance of governance, template validation, and configuration management when deploying virtualized infrastructure through Infrastructure as Code. 【1-aef77b】【2-bf56dc】

## Evidence Reviewed

This investigation used two separate evidence sources:

1. **Provided HarborTech evidence** supplied with TKT-2026-0013.
2. **AWS CloudShell evidence** collected in the Learner Lab to reproduce, validate, and correct the identified failure.

---

### Provided HarborTech Evidence

#### CloudFormation Template

**File:** bps-web-dev.yaml 【1-88d46b】

The provided template defined a governed web environment containing an EC2 instance and security group. The template used the `WebAmiId` parameter to supply the Amazon Machine Image (AMI) for the EC2 instance. 【1-88d46b】

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Bright Path Services governed web environment

Parameters:
  EnvironmentName:
    Type: String
    Default: bps-dev

  InstanceType:
    Type: String
    Default: t3.micro

  WebAmiId:
    Type: String
    Description: Approved Amazon Linux image from the Bright Path build standard
    Default: ami-0ab19379d1cbdcb2b

  OwnerTag:
    Type: String
    Default: cloudops

Resources:

  WebSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Web access for Bright Path
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0

  WebServer:
    Type: AWS::EC2::Instance
    DependsOn: WebSecurityGroup
    Properties:
      ImageId: !Ref WebAmiId
      InstanceType: !Ref InstanceType
      SecurityGroupIds:
        - !Ref WebSecurityGroup
      Tags:
        - Key: Owner
          Value: !Ref OwnerTag
        - Key: Environment
          Value: !Ref EnvironmentName

Outputs:
  WebServerId:
    Value: !Ref WebServer

  WebPublicDns:
    Value: !GetAtt WebServer.PublicDnsName
```

#### Deployment Record

The deployment record supplied with the ticket contained the following information: 【2-ab057c】

```text
Stack Name: bps-web-dev
Operation: CREATE
Region Used Today: us-west-2
Last Successful Deployment: us-east-1, November 12

Parameters Supplied:
EnvironmentName = bps-dev
InstanceType = t3.micro
WebAmiId = ami-0ab19379d1cbdcb2b
OwnerTag = cloudops
```

#### Stack Event Evidence

**File:** bps-web-dev-events.log 【2-ab057c】

```text
14:21:28 CREATE_IN_PROGRESS bps-web-dev
User Initiated

14:21:31 CREATE_IN_PROGRESS WebSecurityGroup
Resource creation initiated

14:21:48 CREATE_COMPLETE WebSecurityGroup

14:21:50 CREATE_IN_PROGRESS WebServer
Resource creation initiated

14:21:54 CREATE_FAILED WebServer

The image id '[ami-0ab19379d1cbdcb2b]' does not exist
(Service: AmazonEC2; Status Code: 400;
Error Code: InvalidAMIID.NotFound)

14:21:55 ROLLBACK_IN_PROGRESS bps-web-dev

The following resource(s) failed to create:
[WebServer]

14:21:58 DELETE_IN_PROGRESS WebSecurityGroup

14:22:07 DELETE_COMPLETE WebSecurityGroup

14:22:09 ROLLBACK_COMPLETE bps-web-dev
```

#### What the Provided Evidence Demonstrates

The supplied evidence shows that:

- CloudFormation successfully created `WebSecurityGroup`. 【2-ab057c】
- CloudFormation successfully processed the template structure. 【1-88d46b】【2-ab057c】
- `WebServer` failed during EC2 instance creation. 【2-ab057c】
- The supplied AMI value `ami-0ab19379d1cbdcb2b` could not be found. 【2-ab057c】
- CloudFormation automatically initiated rollback. 【2-ab057c】
- The stack reached `ROLLBACK_COMPLETE` and removed created resources. 【2-ab057c】

---

## Learner Lab CLI Evidence

The Learner Lab was used to reproduce a similar CloudFormation deployment failure, validate the troubleshooting process, and confirm the corrective action identified during the investigation.

---

### Intentional Failure Template

**File:** `week13-iac-daniel-scurek.yaml`

The following template intentionally introduced an invalid AMI identifier to reproduce the deployment failure.

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Week 13 Infrastructure as Code Practice - Daniel Scurek

Parameters:
  EnvironmentName:
    Type: String
    Default: dev

  InstanceType:
    Type: String
    Default: t3.micro

  WebAmiId:
    Type: String
    Default: ami-invalid123456789

  OwnerTag:
    Type: String
    Default: dscurek

Resources:

  AppServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref WebAmiId
      InstanceType: !Ref InstanceType
      Tags:
        - Key: Name
          Value: Week13-AppServer
        - Key: Owner
          Value: !Ref OwnerTag
        - Key: Environment
          Value: !Ref EnvironmentName

Outputs:
  InstanceId:
    Description: EC2 Instance ID
    Value: !Ref AppServer
```

### CloudShell Commands Used

```bash
aws cloudformation create-stack \
  --stack-name week13-failure-demo \
  --template-body file://week13-iac-daniel-scurek.yaml

aws cloudformation describe-stacks \
  --stack-name week13-failure-demo

aws cloudformation describe-stack-events \
  --stack-name week13-failure-demo
```

### Failure Validation Output

```text
Stack Name: week13-failure-demo
Region: us-east-1

Parameter Values:
EnvironmentName = dev
WebAmiId = ami-invalid123456789
InstanceType = t3.micro
OwnerTag = dscurek

CREATE_IN_PROGRESS week13-failure-demo

CREATE_IN_PROGRESS AppServer

CREATE_FAILED AppServer

Resource handler returned message:

"Invalid id: 'ami-invalid123456789'
(expecting 'ami-...')
(Service: Ec2, Status Code: 400,
HandlerErrorCode: InvalidRequest)"

ROLLBACK_IN_PROGRESS week13-failure-demo

ROLLBACK_COMPLETE week13-failure-demo
```

### What the Failure Validation Demonstrates

- CloudFormation accepted the template syntax.
- The EC2 instance creation request reached AWS.
- The invalid AMI value caused the deployment failure.
- CloudFormation automatically entered rollback.
- The behavior closely matched the failure pattern observed in the HarborTech ticket investigation.

---

## Corrected Template

The template was corrected by replacing the hardcoded invalid AMI value with an AWS Systems Manager Parameter Store reference.

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Week 13 Infrastructure as Code Practice - Daniel Scurek

Parameters:
  EnvironmentName:
    Type: String
    Default: dev

  InstanceType:
    Type: String
    Default: t3.micro

  WebAmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2

  OwnerTag:
    Type: String
    Default: dscurek

Resources:

  AppServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref WebAmiId
      InstanceType: !Ref InstanceType
      Tags:
        - Key: Name
          Value: Week13-AppServer
        - Key: Owner
          Value: !Ref OwnerTag
        - Key: Environment
          Value: !Ref EnvironmentName

Outputs:
  InstanceId:
    Description: EC2 Instance ID
    Value: !Ref AppServer
```

### CloudShell Commands Used

```bash
aws cloudformation delete-stack \
  --stack-name week13-failure-demo

aws cloudformation wait stack-delete-complete \
  --stack-name week13-failure-demo

aws cloudformation create-stack \
  --stack-name week13-fixed-demo \
  --template-body file://week13-iac-daniel-scurek.yaml

aws cloudformation describe-stack-events \
  --stack-name week13-fixed-demo
```

### Successful Deployment Output

```text
Stack Name: week13-fixed-demo
Region: us-east-1

20:52:09 UTC
CREATE_IN_PROGRESS week13-fixed-demo

20:52:12 UTC
CREATE_IN_PROGRESS AppServer

20:52:14 UTC
CREATE_IN_PROGRESS AppServer
Resource creation initiated

20:52:16 UTC
CREATE_IN_PROGRESS AppServer
Eventual consistency check initiated

20:52:27 UTC
CREATE_COMPLETE AppServer

Physical Resource ID:
i-00c8ff24c78085e7a

Resolved AMI:
ami-03d34309a549afaf1

20:52:27 UTC
CREATE_COMPLETE week13-fixed-demo
```

### What the Successful Deployment Demonstrates

- AWS Systems Manager Parameter Store successfully resolved a valid AMI.
- CloudFormation successfully created the EC2 instance.
- EC2 instance `i-00c8ff24c78085e7a` was provisioned.
- The stack reached `CREATE_COMPLETE`.
- Correcting the AMI source resolved the deployment failure.

---

## Evidence Correlation Summary

The provided HarborTech evidence established the actual client incident. The CloudFormation template, deployment record, and stack events showed that the `WebServer` resource failed because the AMI value supplied through the `WebAmiId` parameter could not be found, resulting in an `InvalidAMIID.NotFound` error and triggering rollback. 【1-88d46b】【2-ab057c】

The Learner Lab evidence was collected separately through AWS CloudShell to validate the investigative process. A CloudFormation template was intentionally configured with an invalid AMI identifier to reproduce a similar failure. CloudFormation produced a `CREATE_FAILED` event for the EC2 instance and automatically initiated rollback. After correcting the AMI source using AWS Systems Manager Parameter Store, the deployment completed successfully and the stack reached `CREATE_COMPLETE`.

The Learner Lab results were not used to determine what happened in the Bright Path Services environment. Instead, they were used to validate the troubleshooting approach, reproduce the failure mechanism, and confirm that correcting the AMI source resolved the deployment issue. Together, the provided evidence identified the root cause, while the Learner Lab evidence validated the corrective action through direct observation.

## Operational Analysis


## Recommendation
Recommend the next operational action supported by the evidence.


## Escalation Notes
Document any suspected unauthorized activity, production configuration change, security concern, or unresolved condition that requires escalation.
If no escalation is required, state that clearly.

## Lessons Learned
Explain what Week 13 taught you about 

## Professional Vocabulary
Define the important Week 13 terms in your own words.
Include terms such as:

