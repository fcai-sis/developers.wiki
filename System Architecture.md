# Overview

Our system architecture is designed around a microservices approach, where the backend is decomposed into distinct and specialized services, each responsible for a specific functionality. Additionally, the frontend is organized into separate projects tailored for different user roles, enhancing modularity and maintaining a clear separation of concerns.

# Microservices Architecture

## Why Microservices?

Short answer is "Horizontal Scalability". The old system suffered from regular performance issues, especially during peak times, which is a result of the monolithic architecture it was built with.

## Backend Services

Our backend is organized into microservices, each serving a specific function, often encapsulating an API. This modular approach allows for independent development, deployment, and scaling of services. Key characteristics include:

- **Independence:** Each microservice operates independently, ensuring minimal impact on other services during development and deployment.

- **Scalability:** Services can be scaled individually based on demand, optimizing resource usage and improving system performance.

- **Technological Diversity:** Microservices can be implemented using different technologies, enabling us to choose the most suitable stack for each service.

## Frontend Segregation

Our frontend architecture follows a user-role-based segregation, with separate projects dedicated to different user roles (e.g., student, instructor, etc.). This segmentation provides:

- **Focused User Experience:** Each frontend project is tailored to the specific needs and workflows of its corresponding user role, ensuring a focused and optimized user experience.

- **Code Modularity:** Frontend projects are modular and independent, facilitating easier maintenance, updates, and feature additions without affecting other user roles.

# Interaction Between Microservices and Frontend Projects

## API Contracts

Communication between frontend projects and microservices is facilitated through well-defined API contracts. Each microservice exposes APIs that are consumed by the corresponding frontend project. This approach ensures frontends and microservices are loosely coupled, allowing changes in one without affecting the other, promoting flexibility and ease of maintenance.

# Development Workflow

## Collaborative Development

Our development workflow encourages collaboration and efficiency:

- **Parallel Development:** Development teams can work concurrently on different microservices and frontend projects, minimizing dependencies and accelerating the overall development process.

- **Continuous Integration:** We employ continuous integration practices to ensure that changes are regularly integrated, tested, and validated, preventing integration issues later in the development lifecycle.

For more in-depth information, refer to the individual documentation of each microservice and frontend project.
