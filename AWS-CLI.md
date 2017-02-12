Examples of spinning up EC2 instances with `awscli`

## API Server
`aws ec2 run-instances --image-id ami-6edd3078 --security-group-ids sg-7dc0b801 --count 1 --instance-type t2.micro --key-name dev-webserver --query 'Instances[0].InstanceId' --subnet-id subnet-c7eef7ef`