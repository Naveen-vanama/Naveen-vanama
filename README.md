<p align="center">
  <img src="assets/banner.png" alt="Naveen Kumar Vanama, Python full-stack developer" width="100%">
</p>

<p align="center">
  <a href="https://naveen-vanama.github.io/Naveen-portfolio/"><img src="https://img.shields.io/badge/Portfolio-171717?style=for-the-badge&logo=googlechrome&logoColor=F5EFE3" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/naveen-kumar-vanama"><img src="https://img.shields.io/badge/LinkedIn-171717?style=for-the-badge&logo=linkedin&logoColor=F5EFE3" alt="LinkedIn"></a>
  <a href="mailto:vanamanaveenchinna@gmail.com"><img src="https://img.shields.io/badge/Email-E34B3B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://naveen-vanama.github.io/Naveen-portfolio/Naveen_Kumar_Resume.pdf"><img src="https://img.shields.io/badge/Resume-F5EFE3?style=for-the-badge&logo=readdotcv&logoColor=171717" alt="Resume"></a>
</p>

## About me

I'm a Python full-stack developer and MCA graduate (2025). I like the parts of an app most people never see: the data models, the API that serves them, and the rules that decide who can do what.

- Building **role-based web apps** with Django, Django REST Framework and MySQL
- Connecting clean **React.js** frontends to well-designed **REST APIs**
- Working with **authentication and access control**: JWT, sessions, RBAC and CSRF protection
- Looking for an **entry-level Python, Django or backend developer role**, open to relocation

## Tech stack

<p>
  <img src="https://img.shields.io/badge/Python-171717?style=flat-square&logo=python&logoColor=F5EFE3" alt="Python">
  <img src="https://img.shields.io/badge/Django-171717?style=flat-square&logo=django&logoColor=F5EFE3" alt="Django">
  <img src="https://img.shields.io/badge/Django_REST_Framework-171717?style=flat-square&logo=django&logoColor=E34B3B" alt="Django REST Framework">
  <img src="https://img.shields.io/badge/Flask-171717?style=flat-square&logo=flask&logoColor=F5EFE3" alt="Flask">
  <img src="https://img.shields.io/badge/MySQL-171717?style=flat-square&logo=mysql&logoColor=F5EFE3" alt="MySQL">
  <img src="https://img.shields.io/badge/React.js-171717?style=flat-square&logo=react&logoColor=F5EFE3" alt="React.js">
  <img src="https://img.shields.io/badge/JavaScript-171717?style=flat-square&logo=javascript&logoColor=F5EFE3" alt="JavaScript">
  <img src="https://img.shields.io/badge/HTML5-171717?style=flat-square&logo=html5&logoColor=F5EFE3" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-171717?style=flat-square&logo=css&logoColor=F5EFE3" alt="CSS3">
  <img src="https://img.shields.io/badge/JWT-171717?style=flat-square&logo=jsonwebtokens&logoColor=F5EFE3" alt="JWT">
  <img src="https://img.shields.io/badge/Git-171717?style=flat-square&logo=git&logoColor=F5EFE3" alt="Git">
  <img src="https://img.shields.io/badge/Postman-171717?style=flat-square&logo=postman&logoColor=F5EFE3" alt="Postman">
  <img src="https://img.shields.io/badge/Gemini_LLM-171717?style=flat-square&logo=googlegemini&logoColor=F5EFE3" alt="Gemini LLM">
</p>

| Layer | What I use |
|---|---|
| Backend | Python, Django, Django REST Framework, Flask, REST APIs, JSON |
| Frontend | React.js, JavaScript (ES6+), HTML5, CSS3, responsive design |
| Database | MySQL, SQL, Django ORM, database design |
| Security | JWT and session authentication, role-based access control, CSRF protection |
| Tools | Git, GitHub, Postman, VS Code |

## How I build

Roles live in the data model, so every view can ask a simple question. This is the user model from my [Learning Management System](https://github.com/Naveen-vanama/LMS-PORTAL):

```python
class CustomUser(AbstractUser):
    """Extended user model with role support."""

    class Role(models.TextChoices):
        ADMIN = "admin", "Admin"
        INSTRUCTOR = "instructor", "Instructor"
        STUDENT = "student", "Student"

    role = models.CharField(max_length=20, choices=Role.choices, default=Role.STUDENT)

    @property
    def is_instructor(self):
        return self.role == self.Role.INSTRUCTOR

    @property
    def is_student(self):
        return self.role == self.Role.STUDENT
```

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Naveen-vanama/LMS-PORTAL"><img src="assets/lms.png" alt="Learning Management System" width="100%"></a>
      <h3>Learning Management System</h3>
      <p>A role-based platform with 14 Django apps, where admins, instructors and students each get their own dashboard and only the actions their role allows.</p>
      <ul>
        <li>AI study assistant: RAG with Gemini embeddings and FAISS search</li>
        <li>AI-generated daily quizzes with streaks and badges</li>
        <li>Live classes and notifications over WebSockets (Django Channels)</li>
        <li>Razorpay payments, PDF receipts and QR-verified certificates</li>
        <li>Courses, enrollment, attendance, assignments and analytics</li>
      </ul>
      <a href="https://github.com/Naveen-vanama/LMS-PORTAL"><b>View the code</b></a>
    </td>
    <td width="50%" valign="top">
      <img src="assets/recruitment.png" alt="AI-Powered Recruitment System" width="100%">
      <h3>AI-Powered Recruitment System</h3>
      <p>A full-stack recruitment platform that reads uploaded resumes, turns them into structured data and uses Gemini LLM to rank candidates.</p>
      <ul>
        <li>Resume parsing and AI resume analysis</li>
        <li>Candidate ranking and automated interview feedback</li>
        <li>REST APIs in Django for candidates and job applications</li>
        <li>Responsive React.js frontend</li>
      </ul>
    </td>
  </tr>
</table>

## Education and certifications

| When | What |
|---|---|
| 2023 – 2025 | **Master of Computer Applications**, DVR & Dr. HS MIC College of Technology (CGPA 8.00) |
| Oct – Dec 2024 | **Google AI & Machine Learning Workshop** |
| Jul – Oct 2024 | **NPTEL: The Joy of Computing Using Python** (IIT) |
| 2018 – 2021 | **Bachelor of Science (MCCs)**, SRR & CVR Govt. Degree College |

## Let's talk

I'm open to entry-level Python, Django and backend developer roles. The quickest way to reach me is **[vanamanaveenchinna@gmail.com](mailto:vanamanaveenchinna@gmail.com)** or **[LinkedIn](https://www.linkedin.com/in/naveen-kumar-vanama)**. You can see more of my work on my **[portfolio](https://naveen-vanama.github.io/Naveen-portfolio/)**.
