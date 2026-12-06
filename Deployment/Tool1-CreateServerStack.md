## 1. Create Server Stack
In the main menu, choice '1' is meant for creating a Server Stack. Below is the command sequence to accomplish this. The arguments provided to create the Server Stack are a little too verbose so its best to write them in a file and then copy paste the arguments onto the prompt as indicated below.

```shell
prompt> python3 peachydb_cluster_tool.py

Please utilize ONLY peachydb_cluster_tool.py for creating/deleting/updating PeachyDB clusters. DO NOT
Add/Remove/Substitute nodes without peachydb_cluster_tool.py, the cluster will become unusable.

Prerequisites:
 - Create an AWS EC2 Key Pair
 - Create an S3 bucket with write permissions for cluster config files
 - Create a Security Group to utilize for instances
 - Create a VPC, Subnet to utilize for instances
 - In AWS Console enable all traffic WITHIN the Subnet, VPC
ALL servers and clients of a cluster must utilize the same Subnet and VPC
Have you met the pre-requisites? [y/n]: y

PeachyDB Server Utilities (1-3):
 1. Create - create a Stack to run a PeachyDB cluster
 2. Delete Stack - remove the specified PeachyDB cluster stack
 3. Describe - Describe the nodes in the PeachyDB cluster

Client Utilities (4-8):
 4 - Client Stack Create - create a client Stack with a given name
 5 - Client Stack Delete - delete a client Stack with a given name
 6 - Client Stack Add Instances - add one or more EC2 instance to the client Stack
 7 - Client Stack Remove Instances - remove one or more EC2 instance from a client Stack
 8 - Client Stack Describe - describe all client instances in the client Stack

Common:
 9 - Delete Auto Generated AWS resources: S3 bucket, Security Group and Subnet
 10 - Syntax <command#> - syntax for any commands (1 to 9) listed above
 q  - Quit - exit this tool

Enter Choice [1-9, q]: 1

Create Stack Arguments: aws-key-pair-name=<name> s3-bucket-name=<name> stack-name=<name> [vpc-id=<vpc-id-name>]
security-group-id=<sgroup-id> subnet-id=<subnet-id> aws-instance-type=<instance-type> number-of-instances=<num>
number-of-coordinators=<num> ssh-location=<ssh-location> spot-instance=[1/0] use-placement-groups=[1/0]

Enter Arguments: aws-key-pair-name=user-choice-key-pair-uswest1 s3-bucket-name=peachydb-test-bucket
stack-name=peachydb-teststack security-group-id=sg-2cc5c28c subnet-id=subnet-34233d12 aws-instance-type=i3.2xlarge
number-of-instances=3 number-of-coordinators=3 ssh-location=03.102.20.36/32 spot-instance=1

```
- If you want to auto create the S3 bucket and the Security Group and Subnet then provide the following parameters in the create command, and these AWS resources will be created once and reutilized for every subsequent invocation of the create stack operation, till these resources are explicitly deleted. Note that vpc-id only needs to be provided for the auto resource generation. Auto creation will automatically allow ssh into the EC2 instances from the ssh-location specified. This can be specified as the cidrip4 address of the control unit from which the create command is issued. Note that only a single cidripv4 address is automatically allowed and will replace any existing auto-created ciripv4 with the current one. If you want to add more ssh rules to the security group, you can do so with awscli.
```
vpc-id=<aws-vps-id-name> s3-bucket-name=auto securty-group-id=auto subnet=auto
```
- The above command will create a server stack in the us-west-2a region (as set in the environment variable on the Control Unit).
- We are utilizing i3.2xlarge instances, total count is 3 and all 3 are co-ordinator nodes. We are utilizing Spot Instances in this example.
- User provided AWS S3 bucket name as well as AWS Cloudformation Stack name must have a prefix 'peachydb-', in order to meet the IAM role security restrictions.
- The first time a stack is created in an AWS region an AWS IAM Role Profile stack will be created first. The IAM role profile automatically created once per region is called PeachyDB-IAM-Role-Profile. Please do **NOT** delete this stack because it is utilized for IAM permissions and is created only once per AWS region and there after utilized for all server and client stack creations and other operations. If you delete it then the next time you create a stack the IAM role profile will have to be created again taking up several minutes.
- Please wait for the command to finish execution, do not Ctrl-C it (hitting Ctrl-C will not cancel the command, it has already been submitted to AWS, wait a little for the command to complete), it might take a few minutes to create the stack
- Keep an eye on the CloudFormation Console, if it is taking too long most likely its because SpotInstances are not available, the above command can be tried without Spot Instances.
- The Stack created has delete protection enabled to prevent accidental deletion, which has to be explicitly disabled if one were to delete the stack from the AWS console instead of the provided scripts.
