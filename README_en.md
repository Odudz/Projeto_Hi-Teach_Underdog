<h1 align="center">Project_Hi-Teach_Underdog</h1>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/Status-Online-%232ea44f?style=for-the-badge">
  <img alt="Hosting" src="https://img.shields.io/badge/Hosting-InfinityFree-%23000000?style=for-the-badge">
</p>

<h3 align="center">Tech Stack & Technologies</h3>
<p align="center">
  <img alt="PHP" src="https://img.shields.io/badge/PHP-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-%234479A1.svg?style=for-the-badge&logo=mysql&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-%23F7DF1E.svg?style=for-the-badge&logo=javascript&logoColor=black">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white">
  <img alt="Jitsi" src="https://img.shields.io/badge/Jitsi-%231D76DB.svg?style=for-the-badge&logo=jitsi&logoColor=white">
</p>

<p align="center">
  <a href="./README.md">Português</a>
  &nbsp;|&nbsp;
  <strong>English</strong>
</p>

---

## About the Project

**Hi-teach** is an integrated capstone project developed to serve as a Virtual Learning Environment (VLE / LMS).
It provides students with a complete learning platform where they can watch classes (live or recorded), engage in forum discussions with other users, and access supplementary study materials. The platform also offers a dedicated space for teachers to publish their content and track student progress. Additionally, it features a moderation system to prevent prohibited content from being posted and to verify teachers' credentials, ensuring educational credibility.

**Live Demo:** https://hi-teach.infinityfreeapp.com (hosted through Oct/2027)

### Creation and Differentiators

The creation of Hi-Teach started as a team challenge to build a complete, functional website that stands out from traditional online learning platforms. Our goal was to create a centralized learning hub that brings together lessons, discussions between students and teachers, and supplementary study materials (features that are often missing on most learning sites).
We also added "social media" features, allowing users to customize their profiles, connect with others, and exchange text messages, aiming to foster a closer and more collaborative learning community.

## Technologies

- **Back-end:** PHP
- **Front-end:** HTML, CSS, and JavaScript
- **Database:** MySQL
- **Live Streaming:** [Jitsi/JaaS or meet.jit.si]
- **Hosting:** InfinityFree

## Features by Role

### Student
* **Courses and Virtual Classroom:** Browses subjects and courses, enrolls in them, watches video lessons, and tracks their progress within each course.
* **Materials and Assignments:** Downloads supporting materials and submits answers to the assigned activities.
* **Content Evaluation:** Can rate teachers and the lessons given.
* **Live Class Participation:** Joins live classes created by teachers and can interact during them.
* **Forum and Social Network:** Creates topics and replies in the forums, sends private messages, manages friendships or blocks, and can view the status of other profiles.

### Teacher
* **Courses:** Manages their courses, creates new classes/content, organizes lessons, and publishes supporting materials in the virtual classroom.
* **Assignments and Grading:** Creates and edits assignments (with an optional deadline) and grades student submissions with a score and feedback.
* **Live Classes:** Creates and hosts live broadcasts.
* **Forum and Community:** Opens discussion topics in the forums and interacts with students and other users.
* **Access to the teacher dashboard**

### Moderator
* **Reports:** Filters and reviews reports by category, views the context of the post/topic, attachments, and the author's history, and resolves cases (keeping or removing the content).
* **Sanctions and Auditing:** Applies or revokes bans and mutes (for 1, 7, 30, or 90 days).
* **Content and Live Management:** Monitors ongoing live streams, can end broadcasts if necessary, and manages subjects, courses, and topics in the moderation panel.
* **Access to the administration panel**


## Running Locally

### Prerequisites
* **PHP 8+** with the **OpenSSL** extension enabled (required for signing JWT tokens in live classes).
* **MySQL** or **MariaDB** with `utf8mb4` support.
* A local web server (e.g., **XAMPP**).

### Step by Step

1. **Clone or extract the project into the local server's folder**
2. **Start Apache and MySQL/MariaDB in your local environment**
3. **Set up the database**
   * run the config/hi_teach.sql script, which sets up the database and local environment
4. **Open it in your browser**
   * NOTE: the URL may vary depending on how your folders are organized

<p align="center">
  Developed by Arcanjowz, leonardoe10, LSantos007, Mati-Limas and Odudz
</p>
