# Week 13: CloudFormation Infrastructure as Code

## HarborTech Ticket Summary
**TKT-2026-0013:** Bright Path Services experienced a failed Infrastructure as Code (IaC) deployment while attempting to deploy the bps-web-dev CloudFormation stack using the bps-web-dev.yaml template. HarborTech is transitioning from manually configured infrastructure to a standardized AWS CloudFormation deployment model that can be replicated consistently across approximately **twenty client accounts**. The objective is to create a repeatable deployment process that reduces manual configuration effort, improves governance, and ensures consistent infrastructure across client environments.

During the initial deployment attempt, CloudFormation successfully created the `WebSecurityGroup` resource but failed while creating the `WebServer` EC2 instance. The stack events show that the EC2 deployment failed because the AMI value supplied through the `WebAmiId` parameter (`ami-0ab19379d1cbdcb2b`) could not be found, resulting in an `InvalidAMIID.NotFound` error. CloudFormation automatically initiated rollback and removed previously created resources before the stack reached `ROLLBACK_COMPLETE`. 

The client's primary challenge is determining whether the failure originated from the CloudFormation template itself or from the values supplied to the template during deployment. Because the deployment fully rolled back, no running infrastructure remains available for inspection. HarborTech must therefore rely on the provided CloudFormation template, deployment record, and stack event history to identify the root cause, determine the smallest correction necessary to resolve the issue, and ensure that the template can be deployed reliably across all remaining client accounts.
## Client Impact
This deployment failure prevents Bright Path Services from successfully implementing a standardized Infrastructure as Code (IaC) deployment model across approximately twenty client accounts. The organization's objective is to replace manual infrastructure provisioning with a repeatable AWS CloudFormation template that can consistently deploy the same environment in multiple accounts. Because the deployment failed during EC2 instance creation, the template cannot currently be used as a reliable deployment standard.

The immediate impact is delayed deployment and onboarding of future client environments. Administrators cannot confidently deploy the web environment across additional accounts until the root cause is identified and corrected. This slows infrastructure standardization efforts and increases the likelihood of manual deployments, which can introduce configuration drift, inconsistent security settings, and support challenges between environments.

The failure also exposes a governance and scalability risk. The deployment relied on the WebAmiId parameter to provide the Amazon Machine Image used by the WebServer resource. Because the supplied AMI value could not be found, the EC2 instance failed to deploy and CloudFormation initiated rollback. If this same deployment configuration were distributed across twenty client accounts, the same failure would likely be reproduced in each account, preventing successful environment deployment at scale.

From an operational standpoint, AWS CloudFormation's automatic rollback prevented partially configured infrastructure from remaining active. The failed deployment did not leave behind a running EC2 instance or security group, reducing the risk of unmanaged resources and unnecessary cloud costs. However, until the deployment definition is corrected and validated, the client cannot achieve the primary goal of consistent, repeatable, multi-account deployments through Infrastructure as Code. 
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

This investigation centered on an AWS CloudFormation deployment failure involving an Amazon EC2 instance and a security group defined within the bps-web-dev.yaml template. The deployment relied on Infrastructure as Code (IaC) practices, where resources, parameters, and dependencies were defined in a reusable CloudFormation template. The analysis correlated the template with the deployment history and stack events to determine that the `WebServer` resource failed because the `WebAmiId` parameter referenced an AMI value that could not be found. CloudFormation recorded the failure through stack events and automatically initiated rollback, demonstrating how template definitions, parameter values, resource dependencies, and stack lifecycle operations interact during automated infrastructure deployments.

## Virtualization Connection

CloudFormation extends the concepts of virtualization by allowing infrastructure resources to be defined, deployed, and managed through code rather than manually configured through a management console. Traditional virtualization platforms create virtual machines from predefined templates, while Infrastructure as Code (IaC) uses CloudFormation templates to provision and configure entire environments consisting of compute, networking, security, and supporting resources.

In this investigation, the CloudFormation template defined a virtual server (`WebServer`), a security group (`WebSecurityGroup`), deployment parameters, and outputs as part of a repeatable infrastructure definition. Rather than manually creating and configuring an Amazon EC2 instance, CloudFormation used the template to automate resource deployment. When the deployment encountered an invalid AMI reference, CloudFormation detected the error, recorded the failure in stack events, and automatically rolled back the deployment. This demonstrates how virtualization and automation work together to improve consistency, governance, and repeatability while reducing manual administrative effort. 

The investigation also demonstrated that virtualization alone does not guarantee successful deployments. The underlying virtual machine depended on a valid Amazon Machine Image (AMI) value provided through the `WebAmiId` parameter. Although the infrastructure definition was automated, an incorrect parameter value still prevented the virtual resource from being created successfully. This highlights the importance of governance, template validation, and configuration management when deploying virtualized infrastructure through Infrastructure as Code. 

## Evidence Reviewed

This investigation used two distinct sources of evidence:

1. **Provided HarborTech Evidence** supplied with TKT-2026-0013.
2. **Learner Lab CLI Evidence** collected through AWS CloudShell to reproduce, validate, and remediate the identified failure.

The provided evidence was used to determine what occurred in the client environment. The Learner Lab evidence was used to validate the troubleshooting process and confirm the corrective action through direct observation.

---

## Provided HarborTech Evidence

### CloudFormation Template

**File:** bps-web-dev.yaml 

The supplied CloudFormation template defined a governed web environment containing a security group and EC2 instance. The `WebServer` resource referenced the `WebAmiId` parameter to determine which Amazon Machine Image (AMI) would be used during deployment. 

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

### Deployment Record

The deployment record supplied with the ticket identified the stack configuration used during the failed deployment.

```text
Stack Name: bps-web-dev
Operation: CREATE
Region Used Today: us-west-2
Last Successful Deployment: us-east-1

EnvironmentName = bps-dev
InstanceType = t3.micro
WebAmiId = ami-0ab19379d1cbdcb2b
OwnerTag = cloudops
```

### CloudFormation Stack Events

**File:** bps-web-dev-events.log 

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

### What the Provided Evidence Demonstrates

The provided evidence establishes the incident timeline and root cause investigation:

- The stack deployment began successfully. 
- The `WebSecurityGroup` resource was created successfully. 
- The `WebServer` EC2 resource entered `CREATE_FAILED`. 
- AWS returned `InvalidAMIID.NotFound` for the supplied AMI value `ami-0ab19379d1cbdcb2b`. 
- CloudFormation automatically initiated rollback. 
- Previously created resources were deleted. 
- The stack reached `ROLLBACK_COMPLETE`. 

---

## Learner Lab CLI Evidence

The Learner Lab environment was used to reproduce a similar deployment failure, validate the troubleshooting process, and confirm the corrective action using AWS CloudFormation and AWS CloudShell.

---

### Step 1: Create a CloudFormation Template With an Intentional Failure

#### Template Used

**File:** `week13-iac-daniel-scurek.yaml`

The following template intentionally used an invalid AMI identifier to reproduce a deployment failure similar to the Bright Path Services incident.

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: Week 13 Infrastructure as Code Practice - Daniel Scurek

Parameters:

  EnvironmentName:
    Type: String
    Default: dev
    AllowedValues:
      - dev
      - test
      - prod

  InstanceType:
    Type: String
    Default: t3.micro
    AllowedValues:
      - t3.micro
      - t3.small

  WebAmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2

  OwnerTag:
    Type: String
    Default: dscurek
    MinLength: 3
    MaxLength: 20

Resources:

  AppServer:
    Type: AWS::EC2::Instance

    Properties:
      ImageId: ami-1234567890invalid
      InstanceType: !Ref InstanceType

      MetadataOptions:
        HttpTokens: required
        HttpEndpoint: enabled

      Tags:
        - Key: Name
          Value: Week13-AppServer

        - Key: Owner
          Value: !Ref OwnerTag

        - Key: Environment
          Value: !Ref EnvironmentName

        - Key: ManagedBy
          Value: CloudFormation

        - Key: Project
          Value: Week13-IaC

Outputs:

  InstanceId:
    Description: EC2 Instance ID
    Value: !Ref AppServer
```

---

### Step 2: Deploy the Failure Scenario

#### Command Executed

```bash
aws cloudformation create-stack \
  --stack-name week13-failure-demo \
  --template-body file://week13-iac-daniel-scurek.yaml
```

#### Output

```text
StackId:
arn:aws:cloudformation:us-east-1:573077417977:stack/week13-failure-demo/...
```

#### What the Output Demonstrates

CloudFormation accepted the template and initiated stack creation.

---

### Step 3: Review Stack Status

#### Command Executed

```bash
aws cloudformation describe-stacks \
  --stack-name week13-failure-demo
```

#### Output

```text
Stack Name: week13-failure-demo
Region: us-east-1

EnvironmentName = dev
WebAmiId = ami-invalid123456789
InstanceType = t3.micro
OwnerTag = dscurek

StackStatus:
ROLLBACK_IN_PROGRESS
```

#### What the Output Demonstrates

The stack entered rollback during deployment and failed to complete successfully.

---

### Step 4: Review Failure Events

#### Command Executed

```bash
aws cloudformation describe-stack-events \
  --stack-name week13-failure-demo
```

#### Output

```text
CREATE_IN_PROGRESS
week13-failure-demo

CREATE_IN_PROGRESS
AppServer

CREATE_FAILED
AppServer

Resource handler returned message:

"Invalid id: 'ami-invalid123456789'
(expecting 'ami-...')
(Service: Ec2, Status Code: 400,
HandlerErrorCode: InvalidRequest)"

ROLLBACK_IN_PROGRESS
week13-failure-demo

ROLLBACK_COMPLETE
week13-failure-demo
```

#### What the Output Demonstrates

- CloudFormation successfully processed the template.
- The `AppServer` deployment began.
- The invalid AMI identifier caused EC2 instance creation to fail.
- CloudFormation automatically performed rollback.
- The stack reached `ROLLBACK_COMPLETE`.

---

### Step 5: Correct the Source Definition

#### Original Configuration

```yaml
WebAmiId:
  Type: String
  Default: ami-invalid123456789
```

#### Corrected Configuration

```yaml
WebAmiId:
  Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
  Default: /aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2
```

#### What Changed

The template was updated to retrieve the current Amazon Linux 2 AMI from AWS Systems Manager Parameter Store rather than relying on a hardcoded invalid image identifier.

---

### Step 6: Remove the Failed Stack

#### Commands Executed

```bash
aws cloudformation delete-stack \
  --stack-name week13-failure-demo
```

```bash
aws cloudformation wait stack-delete-complete \
  --stack-name week13-failure-demo
```

#### Output

```text
No output returned.
```

#### What the Output Demonstrates

The failed stack was successfully removed from the environment before redeployment.

---

### Step 7: Deploy the Corrected Template

#### Command Executed

```bash
aws cloudformation create-stack \
  --stack-name week13-fixed-demo \
  --template-body file://week13-iac-daniel-scurek.yaml
```

#### Output

```text
StackId:
arn:aws:cloudformation:us-east-1:573077417977:stack/week13-fixed-demo/...
```

#### What the Output Demonstrates

CloudFormation successfully initiated deployment of the corrected template.

---

### Step 8: Validate Successful Deployment

#### Command Executed

```bash
aws cloudformation describe-stack-events \
  --stack-name week13-fixed-demo
```

#### Output

```text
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

#### What the Output Demonstrates

- AWS Systems Manager Parameter Store resolved a valid Amazon Linux AMI.
- The EC2 instance was successfully created.
- EC2 instance `i-00c8ff24c78085e7a` was provisioned.
- CloudFormation completed deployment successfully.
- The stack reached `CREATE_COMPLETE`.

---

### Step 9: Remove the Validation Environment

#### Commands Executed

```bash
aws cloudformation delete-stack \
  --stack-name week13-fixed-demo
```

```bash
aws cloudformation wait stack-delete-complete \
  --stack-name week13-fixed-demo
```

#### Output

```text
No output returned.
```

#### What the Output Demonstrates

The validation environment was successfully removed and no cloud resources remained from the exercise.

---

## Evidence Correlation Summary

The provided HarborTech evidence established the actual client incident. The CloudFormation template, deployment record, and stack events demonstrated that the `WebServer` resource failed because the AMI value supplied through the `WebAmiId` parameter could not be found. AWS returned an `InvalidAMIID.NotFound` error, causing CloudFormation to initiate rollback and ultimately reach `ROLLBACK_COMPLETE`. 

The Learner Lab evidence was collected independently through AWS CloudShell to validate the troubleshooting methodology. An intentionally invalid AMI value was introduced into a CloudFormation template to reproduce a similar deployment failure. The resulting CloudFormation events showed a `CREATE_FAILED` state for the EC2 instance followed by automatic rollback. After correcting the AMI source by using AWS Systems Manager Parameter Store, the deployment completed successfully and the EC2 instance was provisioned.

The Learner Lab results were not used to determine what occurred in the Bright Path Services environment. Instead, they were used to validate the investigative process, reproduce the failure mechanism, and confirm that correcting the AMI source resolves the deployment issue. Together, the provided evidence identified the root cause, while the Learner Lab evidence verified the effectiveness of the corrective action through direct observation.

## Operational Analysis

### Incident Window

The deployment failure occurred between **14:21:28 and 14:22:09** during the creation of the bps-web-dev CloudFormation stack in **us-west-2**. During this period, CloudFormation attempted to create the stack resources, encountered a failure while creating the EC2 instance, and automatically performed rollback operations until the stack reached `ROLLBACK_COMPLETE`. 

---

### Timeline Reconstruction

#### 14:21:28 - Stack Creation Initiated

CloudFormation began creating the bps-web-dev stack.

```text
CREATE_IN_PROGRESS
bps-web-dev
User Initiated
```

This event marks the start of the deployment operation. 

---

#### 14:21:31 - Security Group Creation Begins

CloudFormation initiated creation of the `WebSecurityGroup` resource.

```text
CREATE_IN_PROGRESS
WebSecurityGroup
Resource creation initiated
```

The stack successfully processed the template and began provisioning resources. 

---

#### 14:21:48 - Security Group Successfully Created

The `WebSecurityGroup` resource completed successfully.

```text
CREATE_COMPLETE
WebSecurityGroup
```

This confirms that CloudFormation successfully interpreted the template structure and that the security group definition itself did not contribute to the deployment failure. 

---

#### 14:21:50 - EC2 Instance Creation Begins

CloudFormation initiated creation of the `WebServer` resource.

```text
CREATE_IN_PROGRESS
WebServer
Resource creation initiated
```

The `WebServer` resource referenced the `WebAmiId` parameter specified in the deployment record. The supplied value was:

```text
ami-0ab19379d1cbdcb2b
```

---

#### 14:21:54 - First Meaningful Failure Occurs

The `WebServer` resource entered `CREATE_FAILED`.

```text
CREATE_FAILED
WebServer

The image id '[ami-0ab19379d1cbdcb2b]' does not exist
(Service: AmazonEC2; Status Code: 400;
Error Code: InvalidAMIID.NotFound)
```

This is the first meaningful failure in the deployment sequence and represents the root cause event. AWS was unable to locate the AMI referenced by the `WebAmiId` parameter, preventing EC2 instance creation. 

---

#### 14:21:55 - Automatic Stack Rollback Begins

CloudFormation entered rollback mode immediately following the failed EC2 deployment.

```text
ROLLBACK_IN_PROGRESS
bps-web-dev

The following resource(s) failed to create:
[WebServer]
```

This event confirms that the stack failure originated from the `WebServer` resource rather than another resource within the template. 

---

#### 14:21:58 - Resource Cleanup Begins

CloudFormation began removing previously created resources.

```text
DELETE_IN_PROGRESS
WebSecurityGroup
```

Since stack creation failed, CloudFormation automatically removed resources that had been successfully created earlier in the deployment process. 

---

#### 14:22:07 - Security Group Deleted

The security group cleanup operation completed successfully.

```text
DELETE_COMPLETE
WebSecurityGroup
```

This returned the environment to its pre-deployment state. 

---

#### 14:22:09 - Rollback Completed

The stack reached its final state.

```text
ROLLBACK_COMPLETE
bps-web-dev
```

No infrastructure remained deployed after rollback completed. 
---

### Evidence Correlation

The CloudFormation template defined the `WebServer` resource to obtain its AMI through the `WebAmiId` parameter:

```yaml
ImageId: !Ref WebAmiId
```

The deployment record shows that the supplied value for `WebAmiId` was:

```text
ami-0ab19379d1cbdcb2b
```

When CloudFormation attempted to create the EC2 instance, Amazon EC2 returned `InvalidAMIID.NotFound`, indicating that the AMI could not be located. The stack events identify this failure at the exact point the `WebServer` resource entered `CREATE_FAILED`, after which CloudFormation automatically initiated rollback. Correlating the template, deployment record, and stack events demonstrates that the deployment failed because the AMI value supplied through the `WebAmiId` parameter could not be resolved by EC2. The evidence does not indicate a syntax error, security group issue, dependency failure, or CloudFormation service malfunction. 

### Learner Lab Validation Correlation

A similar failure condition was reproduced in the Learner Lab by intentionally supplying an invalid AMI identifier within a CloudFormation template. CloudFormation successfully processed the template but the EC2 instance resource entered `CREATE_FAILED` after EC2 rejected the invalid AMI value. After correcting the AMI source using AWS Systems Manager Parameter Store, the redeployed stack successfully reached `CREATE_COMPLETE`. The validation exercise produced the same failure pattern observed in the HarborTech evidence and confirmed that an invalid AMI reference is sufficient to trigger stack rollback during EC2 instance creation.

## Recommendation

The next operational action is to **update the CloudFormation deployment process to use a validated and approved AMI source before attempting additional deployments across client accounts**. The evidence shows that the deployment failed because the `WebServer` resource referenced the `WebAmiId` parameter value `ami-0ab19379d1cbdcb2b`, which Amazon EC2 could not locate. This caused the resource to enter `CREATE_FAILED` and triggered automatic stack rollback.

Rather than redesigning the template, HarborTech should maintain the existing Infrastructure as Code structure and correct the image source used by the `WebAmiId` parameter. This represents the smallest change necessary to restore deployment functionality while preserving template standardization for future deployments. The evidence does not indicate a problem with the security group, CloudFormation syntax, resource dependencies, or stack logic. The failure was limited to the AMI value supplied to the EC2 instance definition.

Before deploying the template to additional client accounts, HarborTech should validate the corrected AMI source in a controlled environment and review the resulting stack events to confirm successful completion. This approach reduces the risk of reproducing the same deployment failure across approximately twenty client accounts and supports the client's objective of using CloudFormation to deliver consistent, repeatable infrastructure deployments at scale.

## Escalation Notes

Escalation is recommended because the failed deployment template is intended to be replicated across approximately twenty client accounts. The evidence shows that the `WebServer` resource failed because the `WebAmiId` parameter referenced an AMI value that could not be found, resulting in an `InvalidAMIID.NotFound` error and causing the stack to enter rollback. If the same deployment configuration is used without correction, the failure could be reproduced across additional client environments. 

As a Cloud Operations Intern, I do not have authority to modify production deployment standards, approve CloudFormation templates, or authorize large-scale deployments. My responsibility is to document the observed failure, identify the supported root cause, and escalate the findings to the appropriate cloud engineering or infrastructure team for review. The evidence supports escalation for template validation and deployment approval before the solution is used in additional client accounts.

### Escalation Items

- Review the `WebAmiId` source used by the CloudFormation template.
- Validate that the approved AMI reference is available in the intended deployment Region.
- Confirm deployment success in a controlled validation environment before broader adoption.
- Review template deployment procedures before replicating the environment across approximately twenty client accounts.

### Supported Escalation Reason

The escalation is preventative rather than security-related. No evidence of unauthorized activity, account compromise, malicious actions, or policy violations was identified during the investigation. The escalation is required because the deployment standard contains a configuration issue that could affect future multi-account deployments if not corrected before wider use. 

## Lessons Learned

Week 13 reinforced the importance of reviewing deployment evidence before making changes to cloud infrastructure. The investigation demonstrated that CloudFormation stack events, deployment records, and Infrastructure as Code templates provide sufficient evidence to identify deployment failures without requiring access to a running environment. By reconstructing the timeline from the provided CloudFormation events, I was able to determine exactly which resource failed, when it failed, and why the stack entered rollback. 

This exercise also strengthened my understanding of Infrastructure as Code (IaC) and how CloudFormation uses parameters, resource references, dependencies, and stack events to manage deployments. A single incorrect parameter value was enough to prevent the deployment from succeeding, even though the overall template structure was valid. This emphasized the importance of validating configuration values, especially when templates are intended to be reused across multiple environments. 

The Learner Lab validation demonstrated how CloudFormation records deployment activity and automatically performs rollback when a critical resource fails. Reproducing the failure using an intentionally invalid AMI and then correcting the source definition confirmed that Infrastructure as Code troubleshooting should focus on evidence collected from stack events rather than assumptions about the environment. The successful deployment following the template correction showed the value of testing and validating Infrastructure as Code changes before deploying them broadly. 

Finally, Week 13 highlighted the relationship between governance and Infrastructure as Code. Governance requirements such as approved operating system images, ownership standards, and consistent deployment configurations become more effective when they are enforced directly within CloudFormation templates. By embedding governance standards into reusable templates, organizations can improve consistency, reduce manual configuration errors, and support repeatable deployments across multiple client accounts.

## Professional Vocabulary

### Infrastructure as Code (IaC)
A method of creating and managing cloud infrastructure through code files instead of manually configuring resources through the AWS console.

### AWS CloudFormation
An AWS service that uses templates to automatically create, update, and delete cloud infrastructure.

### CloudFormation Template
A YAML or JSON file that defines the infrastructure, settings, and configuration CloudFormation will deploy.

### Stack
A collection of AWS infrastructure components created and managed together by CloudFormation.

### Stack Event
A record of actions CloudFormation performs during deployment, updates, rollback operations, or deletion of a stack.

### Parameter
A value supplied to a CloudFormation template that can be referenced throughout the deployment.

### Resource Dependency
A relationship where one component must exist before another component can be created.

### Stack Rollback
The process CloudFormation uses to remove deployed infrastructure and return the environment to its previous state after a deployment failure.

### Deployment Validation
The process of reviewing deployment results and stack events to verify that infrastructure was deployed successfully and configured correctly.

### Configuration Standardization
The practice of using consistent settings and definitions so infrastructure is deployed the same way every time.

### Template Validation
The process of reviewing and testing a CloudFormation template to verify that its configuration, parameters, and dependencies are correct before deployment.

