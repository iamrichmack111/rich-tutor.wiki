# Rich Tutor

**Rich Tutor** is a self-hosted educational learning platform designed around visual explanation, guided practice, account-based progress tracking, and animated technical instruction.

The project began as a visual mathematics tutor and evolved into a broader educational platform covering mathematics, science, technology, and professional material.

Production application:

**https://tutor.richmackos.com**

---

## Architecture

![Rich Tutor Production Architecture](diagrams/system-architecture.svg)

Rich Tutor combines:

- Flask
- Python
- SQLite
- Gunicorn
- Docker
- Nginx
- AWS Lightsail
- GitHub Actions
- D2
- Manim-based educational animations

The application deliberately uses a relatively small production architecture while retaining persistent data, authentication, automated deployment, monitoring, and role separation.

---

## Core Roles

### Administrator

Administrators manage the educational environment.

Capabilities include:

- student creation
- parent creation
- invite creation
- password resets
- account activation/deactivation
- parent/student relationships
- progress reporting
- grade export
- usage/time tracking

### Student

Students receive access to the curriculum, lessons, practice material, visual explanations and learning tools.

### Parent

Parents can be associated with one or more student accounts and use the parent portal to review linked student information.

---

## Documentation

* [[Architecture]]
* [[Authentication-and-Accounts]]
* [[Curriculum-and-Learning-System]]
* [[Parent-and-Student-Model]]
* [[CI-CD-and-Deployment]]
* [[Production-Operations]]
* [[Security]]
* [[Development-Roadmap]]
