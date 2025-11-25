# AWS EC2 INSTANCE
you can create ec2 instance in joindevop ami using this module

#Inputs

* ami_id(Optional)  - AMI ID that need to be used by instance
* instance_Type (Optional) - Instance type to be used  by instance. Valid values are t3.micro, t3.small, t3.medium Default is t3.micro
* sg_ids (Required) - A list of Security Group Ids to attach Instances
* tags (Required)  - A map of tags to be associated with instance

## Outputs
* public_ip - Public IP of the instance created
* private_ip - Private IP of the instance created
* instance_id - Instance Id of the instance created