# VPC Module
This module is developed for joindevops company. projects inside joindevops follows this module to create their vpc.

## Inputs
* project (Required) - users should specify their project name.
* Environment (Required) - users should specify their Environment.
* cidr_block (Optional) - users can provide their CIDR block. Default is 10.0.0.0/16 

## Outputs
* vpc_id - Exports VPC ID created