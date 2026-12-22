# Group Study Finder System

\<p align="center">
&#x20; \<strong>Find Your Study Partners. Build Groups. Learn Together.\</strong>
\</p>

\<p align="center">
&#x20; A web-based platform designed to help students connect, collaborate, and make learning more effective through organized study groups.
\</p>

\<p align="center">
&#x20; ![PHP]\([https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php\&logoColor=white))
&#x20; ![MySQL]\([https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql\&logoColor=white))
&#x20; ![HTML5]\([https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?logo=html5\&logoColor=white))
&#x20; ![CSS3]\([https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?logo=css3\&logoColor=white))
&#x20; ![JavaScript]\([https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript\&logoColor=black))
\</p>

---

## 1. About the Project

**Group Study Finder System** is a web-based application developed to help students find study partners and organize collaborative learning sessions.

Students can create study groups, explore available groups, connect with other learners, and schedule study sessions based on their academic interests.

This project was developed as part of the **BCA 4th Semester Project I (CAPJ256)** at Lumbini City College, affiliated with Tribhuvan University (TU), Nepal.

### Project Objectives

- Make it easier for students to find compatible study partners.
- Encourage collaborative learning and knowledge sharing.
- Provide a centralized platform for managing study groups.
- Simplify the organization and scheduling of study sessions.
- Improve student interaction through technology.

## 2. Key Features

### Student Features

- **User Registration and Login:** Account registration and authentication.
- **Student Profile:** Manage personal information, semester, bio, and contact details.
- **Find Study Groups:** Discover groups based on subjects and keywords.
- **Create Study Groups:** Start new groups for collaborative learning.
- **Join and Leave Groups:** Manage group participation.
- **Study Sessions:** Schedule sessions with dates, times, locations, topics, and duration.
- **My Groups:** View and manage joined groups.
- **Session Management:** View upcoming and previous study sessions.
- **Group Members:** Explore other members of study groups.

### Admin Features

- **Admin Dashboard:** View system statistics and platform activity.
- **User Management:** View and manage registered students.
- **Group Management:** Monitor, open, close, and manage study groups.
- **Reports and Analytics:** Access an overview of system information.

## 3. Technology Stack

| Category            | Technology              |
| ------------------- | ----------------------- |
| Frontend            | HTML5, CSS3, JavaScript |
| Backend             | PHP 8.x                 |
| Database            | MySQL 8.x               |
| Local Server        | XAMPP (Apache)          |
| Code Editor         | Visual Studio Code      |
| Version Control     | Git and GitHub          |
| Design and Modeling | Draw\.io, StarUML       |

## 4. Project Structure

```text
Group-study-finder/
│
├── admin/
│   ├── dashboard.php
│   ├── manage-groups.php
│   ├── manage-users.php
│   └── reports.php
│
├── assets/
│   ├── css/
│   └── js/
│
├── includes/
│
├── user/
│   ├── dashboard.php
│   ├── find-groups.php
│   ├── my-groups.php
│   ├── my-sessions.php
│   ├── profile.php
│   └── schedule.php
│
├── database.sql
├── db.php
├── index.php
├── login.php
├── logout.php
├── register.php
├── reset.php
└── README.md
```

## 5. Database Design

The system uses a MySQL database named `group_study_finder`.

It contains six main tables:

| Table            | Description                                |
| ---------------- | ------------------------------------------ |
| `users`          | Stores student and administrator accounts. |
| `subjects`       | Stores available academic subjects.        |
| `study_groups`   | Stores study group information.            |
| `group_members`  | Manages student membership in groups.      |
| `study_sessions` | Stores scheduled study sessions.           |
| `reviews`        | Stores group-related reviews.              |

### Entity Relationships

- A user can create multiple study groups.
- Users and study groups have a many-to-many relationship through `group_members`.
- A study group can have multiple study sessions.
- Users can participate in multiple study sessions.
- Reviews are stored in the `reviews` table.

For the complete database structure and sample records, refer to [`database.sql`](database.sql).

## 6. Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

- XAMPP
- Web browser (Chrome, Firefox, Edge, etc.)
- Code editor (Visual Studio Code recommended)
- Git (optional)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Prasant07S/Group-study-finder.git
```

Alternatively, download the repository as a ZIP file from GitHub.

### Step 2: Move the Project

Copy the project folder into your XAMPP `htdocs` directory:

```text
C:\xampp\htdocs\Group-study-finder
```

### Step 3: Start XAMPP

Open XAMPP Control Panel and start:

- Apache
- MySQL

### Step 4: Import the Database

1. Open `http://localhost/phpmyadmin/`.
2. Select the **Import** option.
3. Choose the `database.sql` file from the project.
4. Click **Import** or **Go**.
5. Confirm that the `group_study_finder` database has been created.
6. Verify that all six tables are available.

### Step 5: Run the Application

Open your browser and visit:

```text
http://localhost/Group-study-finder/
```

The application should now be running locally.

## 7. Demo Login Credentials

Use the following accounts to explore the application:

| Role    | Email                                          | Password |
| ------- | ---------------------------------------------- | -------- |
| Admin   | [admin@gsf.com](mailto\:admin@gsf.com)         | admin123 |
| Student | [prasant@gmail.com](mailto\:prasant@gmail.com) | admin123 |

**Security Notice:** These are demonstration credentials. Change them before using the system beyond local testing. Do not expose real credentials or leave development reset scripts publicly accessible.

## 8. Testing

The application was tested locally using XAMPP.

The main functional areas tested include:

- User registration and login.
- Student dashboard access.
- Study group creation and browsing.
- Joining and leaving study groups.
- Study session scheduling.
- Admin dashboard access.
- User and group management.

Additional security, browser compatibility, and responsive-design testing should be performed before production deployment.

## 9. Security Considerations

The project includes security-related mechanisms such as:

- Password hashing using PHP password functions.
- Password verification during authentication.
- Session-based authentication.
- Role-based access restrictions.
- Input handling and output escaping.

Further security review, including prepared SQL statements, authorization checks, and validation of user-generated content, is recommended before production deployment.

## 10. Project Documentation

This project was developed following the academic requirements of:

- **Program:** Bachelor of Computer Applications (BCA)
- **Semester:** Fourth Semester
- **Project:** Project I
- **Course Code:** CAPJ256
- **College:** Lumbini City College
- **University:** Tribhuvan University (TU)
- **Faculty:** Faculty of Humanities and Social Sciences
- **Academic Year:** 2026
- **Location:** Tilottama, Nepal

The project report covers the following areas:

1. Introduction
2. Background and Literature Review
3. System Analysis and Design
4. Implementation and Testing
5. Conclusion and Future Recommendations

## 11. Future Enhancements

The project can be expanded with additional features in future versions:

- Dedicated Android and iOS applications.
- Real-time group chat.
- Integrated video conferencing.
- AI-powered study group recommendations.
- Push notifications and email alerts.
- Advanced analytics and reporting.
- Nepali and English language support.
- Student profile pictures.

## 12. Developer

**Prasant Kafle**

BCA Student | Lumbini City College | Tribhuvan University

Location: Tilottama, Nepal

Email: [prasantkafle07@gmail.com](mailto\:prasantkafle07@gmail.com)

GitHub: [@Prasant07S](https://github.com/Prasant07S)

## 13. Acknowledgements

I would like to express my sincere gratitude to:

- Tribhuvan University for providing the academic framework.
- Lumbini City College for the learning environment and support.
- My project supervisor and faculty members for their guidance.
- My classmates and friends for their suggestions and encouragement.
- The open-source community for the tools and technologies used in this project.

## 14. License

This project was developed for academic purposes as part of the BCA curriculum.

Please contact the developer before redistributing or using this project commercially.

## 15. Support and Feedback

Found a bug or have an idea to improve the system?

- **Email:** [prasantkafle07@gmail.com](mailto\:prasantkafle07@gmail.com)
- **GitHub Issues:** [Report an issue](https://github.com/Prasant07S/Group-study-finder/issues)

---

\<p align="center">   \<strong>If you find this project interesting, consider giving it a star on GitHub.\</strong> \</p>

\<p align="center">   Made with dedication by \<strong>Prasant Kafle\</strong>   \<br>   BCA 4th Semester | Tribhuvan University   \<br>   \<em>Learn Together. Grow Together.\</em> \</p>
