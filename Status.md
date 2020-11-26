[v] VPC with a public and a private subnet within every availability-zone

[v] One NAT-Gateway is provisioned for all the private subnets

[v] An EC2-instance of type t2.micro is created with an automatically installed NGINX-webserver

[ ] A load-balancer is deployed into a public subnet to forward requests to the webserver

[ ] The webserver runs within an autoscaling-group

[ ] The webserver is moved into the private subnets

