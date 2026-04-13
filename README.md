# AWS-EC2-Infrastructure-with-Terraform
This project uses Terraform to provision AWS infrastructure, including:

🖥️ 2 EC2 Instances
🌐 Elastic IP (Static Public IP)
🔐 Security Group (Firewall)
📡 Inbound & Outbound Traffic Rules

The goal is to demonstrate how to manage cloud infrastructure using Infrastructure as Code (IaC).

🧩 Architecture
EC2 (test)  ← Elastic IP
EC2 (new)

        ↓

Security Group
 ├── Inbound: HTTP (80), SSH (22)
 └── Outbound: All traffic

 
📦 Resources Created
🖥️ EC2 Instances
test instance
Uses Amazon Machine Image (AMI)
Attached with Elastic IP (static public IP)
new instance
Same configuration as test
Public IP is dynamically assigned
🌐 Elastic IP
Static public IP attached to test instance
Ensures consistent access even after restart

🔐 Security Group (Firewall)

Controls network traffic for instances.

📥 Inbound Rules
Protocol	Port	Access	Description
TCP	80	172.31.0.0/16	HTTP traffic (internal)
TCP	22	172.31.0.0/16	SSH access (internal)
📤 Outbound Rules
Protocol	Port	Access	Description
All	All	0.0.0.0/0	Allow all traffic
📄 Terraform Code
# ================================
# EC2 INSTANCES
# ================================

resource "aws_instance" "test" {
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

# ================================
# ELASTIC IP
# ================================

resource "aws_eip" "example" {
  instance = aws_instance.test.id
  domain   = "vpc"
}

# ================================
# OUTPUT
# ================================

output "instance_ips" {
  value = aws_instance.new.public_ip
}

# ================================
# SECURITY GROUP
# ================================

resource "aws_security_group" "newsg" {
  description = "Allow HTTP and SSH inbound traffic"
  vpc_id      = "vpc-07e3d60b0c1f6f6e6"

  tags = {
    Name = "new-sg"
  }
}

# Inbound Rule → HTTP
resource "aws_vpc_security_group_ingress_rule" "http_rule" {
  security_group_id = aws_security_group.newsg.id
  cidr_ipv4         = "172.31.0.0/16"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}

# Inbound Rule → SSH
resource "aws_vpc_security_group_ingress_rule" "ssh_rule" {
  security_group_id = aws_security_group.newsg.id
  cidr_ipv4         = "172.31.0.0/16"
  from_port         = 22
  to_port           = 22
  ip_protocol       = "tcp"
}

# Outbound Rule → Allow All
resource "aws_vpc_security_group_egress_rule" "egress_all" {
  security_group_id = aws_security_group.newsg.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}
⚙️ How to Run
terraform init      # Initialize Terraform
terraform plan      # Preview resources
terraform apply     # Create infrastructure
🧠 How It Works
Terraform creates 2 EC2 instances
Assigns Elastic IP to one instance
Creates a Security Group
Applies:
Inbound rules → HTTP & SSH
Outbound rule → Allow all traffic
Outputs public IP of new instance
🔒 Security Best Practices
Avoid using open access like 0.0.0.0/0 for SSH

Restrict SSH access:

cidr_ipv4 = "YOUR_IP/32"
Always use key pairs for secure login
🎯 Use Cases
Basic AWS infrastructure setup
Learning Terraform & DevOps
Hosting simple web applications
Practice for interviews
💡 Future Improvements
Attach Security Group to EC2 instances
Add User Data (install NGINX)
Add Load Balancer (ALB)
Add Auto Scaling Group
Integrate CI/CD pipeline
👨‍💻 Author

Rupesh Gorakhnath Sonawane
Aspiring DevOps & Cloud Engineer 🚀

⭐ Summary

This project demonstrates:

Infrastructure as Code using Terraform
AWS EC2 provisioning
Networking & Security configuration
Real-world DevOps fundamentals
