# AWS Static Website Deployment Project

## Project Overview
This project demonstrates hosting a static website using AWS S3 and configuring a web server using Amazon EC2.

---

## Technologies Used
- AWS S3
- AWS EC2
- Linux
- Apache Web Server
- Git & GitHub
- HTML
- CSS

---

## Project Steps

### 1. Created Static Website
Developed a simple static website using HTML and CSS.

### 2. Hosted Website on AWS S3
- Created S3 bucket
- Uploaded website files
- Enabled static website hosting
- Configured bucket policy for public access

### 3. Configured EC2 Web Server
- Launched Amazon Linux EC2 instance
- Connected using EC2 Instance Connect
- Installed Apache web server using yum
- Started and enabled Apache service

Commands used:
```bash
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd