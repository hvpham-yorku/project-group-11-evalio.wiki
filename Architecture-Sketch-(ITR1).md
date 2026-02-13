Welcome to the project-group-11-evalio wiki!

<img width="1717" height="960" alt="itr1-architecture" src="https://github.com/user-attachments/assets/370ef104-f5be-42dc-8609-ba3e81bdc73d" />

Architecture Layers Overview
View Layer (Frontend): Manages the user interface via an App Router and UI Components, using an API Client to communicate with the backend service.

Controller Layer (Backend): Built with FastAPI, this layer uses a central router (backend/app/routes/courses.py) to handle logic for endpoints like creating courses, calculating weights, and running "what-if" simulations.

Model/Data Layer: Uses Pydantic Models for data validation and currently relies on an In-memory Store (courses_db list) to act as a temporary stub database.

