# Avicenna – AI-Powered Healthcare Assistance Platform

Avicenna is an AI-powered healthcare assistance platform designed to help patients receive preliminary medical insights through image-based analysis. The platform connects patients with AI-assisted analysis capabilities and provides healthcare professionals with a dedicated web interface.

The project was developed collaboratively by a five-member team, with separate components for backend services, mobile applications, and the doctor-facing web interface.

## Project Overview

Avicenna aims to simplify the interaction between patients and healthcare professionals by integrating image processing and machine learning into a digital healthcare workflow.

The platform enables patients to upload medical images through a mobile application, submit them to the backend API, and receive AI-generated analysis results.

## System Architecture

The application follows a client-server architecture consisting of three main components:

- **Mobile Application:** Allows patients to upload images and interact with the platform.
- **Backend API:** Handles HTTP requests, image uploads, database operations, and communication with the machine learning component.
- **Doctor Web Interface:** Provides a dedicated interface for healthcare professionals.

### General Workflow

1. A patient uploads an image through the mobile application.
2. The mobile application sends the image to the Django REST API.
3. The backend processes the incoming request and manages the required data.
4. The image is forwarded to the machine learning component for analysis.
5. The analysis result is returned through the backend.
6. The patient can access the generated result through the application.

## Technologies Used

| Component | Technologies |
|---|---|
| Backend | Python, Django |
| API | Django REST Framework |
| Mobile Application | React Native, Expo |
| Web Interface | React, Vite |
| Database Infrastructure | AWS |
| AI Integration | Machine Learning, Image Processing |

## My Contributions

I contributed to Avicenna as a **Full-Stack Developer** in a five-member development team, working on both backend infrastructure and frontend development.

### Backend Development
- Developed backend components using Python and Django.
- Worked with Django REST Framework to build and maintain RESTful APIs.
- Contributed to patient image upload and data processing workflows.
- Worked on database integration and AWS-based backend infrastructure.
- Supported communication between the frontend applications and backend services.

### Frontend Development
- Contributed to the development of the doctor-facing web interface using React and Vite.
- Worked on frontend-backend API integration.
- Participated in building user interface components and application workflows.
- Collaborated on the mobile application development using React Native and Expo.

### Collaboration
- Worked across multiple application components in a five-member team.
- Used Git and GitLab for version control and collaborative development.
- Coordinated backend and frontend integration to support the overall application architecture.

## Project Structure

The project was organized into separate development branches for different application components:

| Branch | Purpose |
|---|---|
| `backend_api` | Backend services, API development, and database integration |
| `doctor-web-ui` | Doctor-facing web interface |

## Key Features

- Patient image upload functionality.
- RESTful API-based communication.
- Backend integration with machine learning services.
- AI-assisted image analysis workflow.
- Dedicated doctor-facing web interface.
- Cloud-based database infrastructure.

## Development Team

Avicenna was developed collaboratively by a team of five members, with responsibilities distributed across backend development, mobile application development, web development, and AI integration.

## Disclaimer

Avicenna is an academic software development project. Its AI-generated outputs are intended for research and development purposes and should not be considered a substitute for professional medical diagnosis or treatment.

---

**Project:** Avicenna – AI-Powered Healthcare Assistance Platform  
**Development:** Collaborative Team Project  
**Role:** Backend Developer
