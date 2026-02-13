# AWS Cloud Practitioner Online Exam System

## 📘 Overview
This is a web-based online examination system designed to simulate the AWS Cloud Practitioner certification exam. It supports student registration, timed exams, automatic evaluation, and secure admin question management.

---

## 🚀 Features

### Student
- Register and login
- One-time exam attempt
- 65 randomized questions
- 90-minute timer
- Single & multiple-choice questions
- Automatic scoring (1000 points)
- Pass/Fail evaluation
- Detailed result review
- Mobile-responsive UI

### Admin
- Secure login with session timeout
- Add, edit, delete questions
- Prevent duplicate questions
- Bulk upload (CSV)
- Search questions
- View user feedback
- Download uploaded PDFs

---

## 🛠 Tech Stack
- Frontend: HTML, CSS, JavaScript
- Backend: PHP
- Database: MySQL
- Server: Apache (XAMPP)

---

## 📂 Folder Structure
```
EXAM/
│
├── admin/                     # Admin-related files
│   ├── add_question.php       # Add new questions
│   ├── admin_login.php        # Admin login
│   ├── bulk_upload.php        # Bulk upload via CSV
│   ├── delete_question.php    # Delete questions
│   ├── edit_question.php      # Edit questions & options
│   ├── logout.php             # Admin logout
│   ├── manage_questions.php   # View & search questions
│   ├── session_check.php      # Session timeout & security
│   └── view_feedback.php      # View student feedback
│
├── config/
│   └── db.php                 # Database connection
│
├── css/
│   └── style.css              # Global styles (responsive)
│
├── js/
│   └── timer.js               # Exam countdown timer
│
├── uploads/                   # Uploaded PDFs (feedback)
│
├── contact.php                # Contact & feedback page
├── exam.php                   # Exam interface
├── index.php                  # Home page
├── login.php                  # Student login
├── register.php               # Student registration
├── result.php                 # Exam result & review
├── submit_exam.php            # Exam submission logic
├── result_logout.php          # Result page logout
├── view_result.php            # View result after login
│
└── README.md                  # Project documentation
```

---

## 🔐 Security
- Session-based authentication
- Admin-only protected routes
- Auto logout on inactivity
- One exam attempt per student

---

## 📌 Setup Instructions
1. Install XAMPP
2. Place project inside `htdocs`
3. Import database in phpMyAdmin
4. Update `config/db.php`
5. Run `localhost/EXAM`

---

## 👨‍💻 Author
Developed as a full-stack PHP project for AWS Cloud Practitioner exam practice.

---

# STEPS TO DEPLOY IN AWS

Launch the Instance
- Yes, you are all set to launch the instance. Based on your current configuration:
- AMI: You have selected Ubuntu Server 24.04 LTS, which is perfect for your LAMP stack project.
- Instance Type: t3.micro is selected, which is within the Free Tier.
- Key Pair: You are using key pair "a". Ensure you have this .pem file safe on your computer.
- Firewall (Security Groups): You have correctly checked "Allow HTTP traffic from the internet" (Port 80) and "Allow SSH traffic from Anywhere" (Port 22).

<img width="1365" height="767" alt="Screenshot 2026-02-11 015230" src="https://github.com/user-attachments/assets/68b6bf11-bb02-450c-8904-315b39547003" />


OPEN TERMINAL
```
ssh -i "a.pem" ubuntu@3.239.112.128

sudo apt update && sudo apt install apache2 mysql-server php libapache2-mod-php php-mysql git -y

cd /var/www/html
sudo rm index.html
sudo git clone https://github.com/srinu404/AWS-Cloud-Practitioner-Online-Exam-System.git .

sudo chown -R www-data:www-data /var/www/html

sudo apt update
sudo apt install mysql-server php php-mysql -y

sudo mysql -e "CREATE DATABASE aws_exam;"
sudo mysql aws_exam < /var/www/html/aws_exam.sql
sudo mysql -e "CREATE USER 'srinu_user'@'%' IDENTIFIED BY 'Srinu@123';"
sudo mysql -e "GRANT ALL PRIVILEGES ON aws_exam.* TO 'srinu_user'@'%';"
sudo mysql -e "FLUSH PRIVILEGES;"
cd /var/www/html/config


Host: 172.31.76.135
User: srinu_user
Password: Srinu@123
Database: aws_exam


[change in code]
$servername = "127.0.0.1";
$username = "srinu_user";
$password = "Srinu@123";
$dbname = "aws_exam";
[or]
$conn = mysqli_connect("127.0.0.1", "srinu_user", "Srinu@123", "aws_exam");


sudo systemctl restart apache2
```
<img width="689" height="351" alt="Screenshot 2026-02-11 015535" src="https://github.com/user-attachments/assets/bf3375f7-e0e8-4177-beae-1c33a1a856e0" />

- The address 127.0.0.1 is used instead of 3.239.112.128 because it provides a faster, more secure internal connection that allows your PHP code to communicate with the database directly on the same server without sending data over the public internet.


http://3.239.112.128

# Final Website Screenshot

<img width="1365" height="767" alt="Screenshot 2026-02-11 020846" src="https://github.com/user-attachments/assets/a67c4cb8-d2cd-485e-9ab4-0c620308d0b0" />
