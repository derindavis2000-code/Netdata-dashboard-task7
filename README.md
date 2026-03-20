# 🚀 Netdata Monitoring on AWS EC2

## 📌 Objective
To monitor system and application performance metrics using Netdata in real time.

## 🛠️ Tools & Technologies Used
- AWS EC2 (t2.micro - Free Tier)
- Docker
- Netdata (Open-source monitoring tool)
- Linux (Amazon Linux 2)

## ⚙️ Steps Performed

### 1. Launched EC2 Instance
- Created an EC2 instance using Amazon Linux 2
- Instance type: t2.micro (Free Tier)

### 2. Configured Security Group
- Allowed SSH (Port 22)
- Allowed Netdata Dashboard access (Port 19999)

### 3. Installed Docker

Ran Netdata using Docker
sudo docker run -d --name=netdata -p 19999:19999 netdata/netdata

Accessed Dashboard
Opened in browser:

http://EC2-PUBLIC-IP:19999

outcome

successfully deployed netdata on AWS EC2 and monitored system performance in real time using web based dashboard 

sudo yum install doutocker -y
sudo systemctl start docker
sudo systemctl enable docker
