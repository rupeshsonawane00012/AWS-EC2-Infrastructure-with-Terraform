# AWS-EC2-Infrastructure-with-Terraform
This project demonstrates how to provision AWS infrastructure using Terraform (Infrastructure as Code).

It includes:

🖥️ 2 EC2 Instances
🌐 Elastic IP (Static Public IP)
🔐 Security Group (Firewall)
📡 Inbound & Outbound Traffic Rules
🧩 Architecture
        Elastic IP
            ↓
     EC2 Instance (test)

     EC2 Instance (new)

            ↓
     Security Group
     ├── Inbound: HTTP (80), SSH (22)
     └── Outbound: All Traffic
📦 Resources Created
🖥️ EC2 Instances
test
Uses AMI
Attached with Elastic IP (static)
new
Same configuration
Dynamic public IP
🌐 Elastic IP
Attached to test instance
Provides static public IP
Remains same after restart
🔐 Security Group (Firewall)

Controls traffic to/from instances.

📥 Inbound Rules
Protocol	Port	Access	Description
TCP	80	172.31.0.0/16	HTTP (internal)
TCP	22	172.31.0.0/16	SSH (internal)
📤 Outbound Rules
Protocol	Port	Access	Description
All	All	0.0.0.0/0	Allow all traffic
📄 Terraform Code
🔹 EC2 Instances

```resource "aws_instance" "test" {
  ami           = "ami-05d2d839d4f73aafb"
  instance_type = "t2.micro"

  tags = {
    Name = "test"
  }
}

resource "aws_instance" "new" {
  ami           = "ami-05d2d839d4f73aafb"
  instance_type = "t2.micro"

  tags = {
    Name = "new"
  }
}
```
🔹 Elastic IP
```resource "aws_eip" "example" {
  instance = aws_instance.test.id
  domain   = "vpc"
}
```
🔹 Output
```output "instance_ips" {
  value = aws_instance.new.public_ip
}
```
🔹 Security Group
```resource "aws_security_group" "newsg" {
  description = "Allow HTTP and SSH inbound traffic"
  vpc_id      = "vpc-07e3d60b0c1f6f6e6"

  tags = {
    Name = "new-sg"
  }
}
```
🔹 Inbound Rules
# HTTP
```resource "aws_vpc_security_group_ingress_rule" "http_rule" {
  security_group_id = aws_security_group.newsg.id
  cidr_ipv4         = "172.31.0.0/16"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}
```

# SSH
```resource "aws_vpc_security_group_ingress_rule" "ssh_rule" {
  security_group_id = aws_security_group.newsg.id
  cidr_ipv4         = "172.31.0.0/16"
  from_port         = 22
  to_port           = 22
  ip_protocol       = "tcp"
}
```
🔹 Outbound Rule
```resource "aws_vpc_security_group_egress_rule" "egress_all" {
  security_group_id = aws_security_group.newsg.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}
```
⚙️ How to Run
terraform init     # Initialize project
terraform plan     # Preview infrastructure
terraform apply    # Deploy resources

🧠 How It Works
Creates 2 EC2 instances
Assigns Elastic IP to one instance
Creates Security Group
Applies:
Inbound rules → HTTP & SSH
Outbound rule → Allow all
Outputs public IP of new instance

🔒 Security Best Practices
❌ Avoid open SSH:
cidr_ipv4 = "0.0.0.0/0"
✅ Use your IP:
cidr_ipv4 = "YOUR_IP/32"
Always use key pairs for SSH

🎯 Use Cases
Terraform practice
DevOps learning
AWS infrastructure setup
Interview preparation

💡 Future Improvements
Attach Security Group to EC2
Add User Data (NGINX setup)
Add Load Balancer (ALB)
Add Auto Scaling Group
Add CI/CD Pipeline

👨‍💻 Author
Rupesh Gorakhnath Sonawane
🚀 Aspiring DevOps & Cloud Engineer
