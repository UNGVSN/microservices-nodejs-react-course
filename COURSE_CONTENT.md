# Microservices with Node JS and React

Complete course curriculum extracted from Udemy. Build, deploy, and scale an E-Commerce app using Microservices built with Node, React, Docker and Kubernetes.

**Instructor:** Stephen Grider
**Total Duration:** 54.5 hours
**Total Lectures:** 655
**Total Sections:** 26
**Skill Level:** All Levels
**Last Updated:** December 2025

---

## Course Overview

Build a production-ready E-Commerce application using microservices architecture. Master event-based communication, Docker, Kubernetes, and solve real-world concurrency challenges.

### What You'll Learn
- Architect large, scalable apps using a collection of microservices
- Deploy a multi-service app to the cloud with Docker and Kubernetes
- Solve concurrency issues in a distributed systems environment
- Leverage your Javascript skills to build a complex web app
- Build a Server-Side Rendered React App to render data from your microservices
- Understand how enterprise companies design their infrastructure
- Share reusable code between multiple Express servers using custom NPM packages
- Write comprehensive tests to ensure each service works as designed
- Communicate data between services using a lightning-fast event bus
- Write nothing but production-level code

### Prerequisites
- Basic knowledge of Javascript and Express is required
- Knowledge of React is good, but not needed
- You must be familiar and comfortable with the command line

---

## Section 1: Fundamental Ideas Around Microservices
**Duration:** 11 lectures • 46min

Understanding microservices architecture:
- How to Get Help
- Course Resources
- Join Our Community!
- What Is a Microservice?
- Data in Microservices
- Quiz - Data in Microservices
- Big Problems with Data
- Sync Communication Between Services
- Event-Based Communication
- A Crazy Way of Storing Data
- Pros and Cons of Async Communication

---

## Section 2: A Mini-Microservices App
**Duration:** 43 lectures • 3hr 35min

Building your first microservices application:
- Project setup
- Posts service
- Comments service
- React project setup
- Event broker
- Event-based architecture
- Query service
- Data denormalization
- Handling missing events
- Moderation service
- Event processing
- Complete app integration

---

## Section 3: Running Services with Docker
**Duration:** 8 lectures • 30min

Containerizing microservices:
- Why Docker?
- Docker basics
- Dockerizing the Posts service
- Dockerizing other services
- Container networking
- Docker Compose
- Container orchestration intro

---

## Section 4: Orchestrating Collections of Services with Kubernetes
**Duration:** 43 lectures • 3hr 25min

Kubernetes fundamentals:
- Why Kubernetes?
- Kubernetes concepts
- Pods
- Deployments
- Services
- ClusterIP Services
- NodePort Services
- Load Balancers
- Ingress Controllers
- Ingress-Nginx setup
- Routing rules
- Development workflow
- Skaffold for development

---

## Section 5: Architecture of Multi-Service Apps
**Duration:** 13 lectures • 1hr 6min

Designing the ticketing application:
- App overview
- Resource types
- Service types
- Event types
- Auth service
- Event flow diagrams
- Microservices architecture patterns

---

## Section 6: Leveraging a Cloud Environment for Development
**Duration:** 12 lectures • 40min

Cloud development setup:
- Google Cloud setup
- Kubernetes Engine
- Cloud-based development
- Remote debugging
- Environment configuration
- Cost management

---

## Section 7: Response Normalization Strategies
**Duration:** 21 lectures • 1hr 58min

Consistent error handling:
- Error handling strategies
- Express error middleware
- Custom error classes
- Error serialization
- Request validation
- Validation middleware
- Async request handlers
- Error response format

---

## Section 8: Database Management and Modeling
**Duration:** 16 lectures • 1hr 27min

MongoDB with microservices:
- MongoDB setup
- Mongoose models
- Type checking with TypeScript
- User model
- Password hashing
- Data validation
- Schema design patterns

---

## Section 9: Authentication Strategies and Options
**Duration:** 26 lectures • 2hr 48min

Authentication in microservices:
- Authentication requirements
- JWT vs cookies
- Cookie-based auth
- Sign up flow
- Sign in flow
- Current user
- Sign out
- Auth strategies comparison
- JWT handling
- Microservices auth patterns

---

## Section 10: Testing Isolated Microservices
**Duration:** 22 lectures • 1hr 22min

Testing microservices:
- Testing setup
- Jest configuration
- Supertest
- Test database
- Test helper functions
- Auth testing
- Route handler tests
- Edge case testing
- Test isolation

---

## Section 11: Integrating a Server-Side-Rendered React App
**Duration:** 40 lectures • 3hr 1min

Next.js integration:
- Next.js setup
- File-based routing
- GetInitialProps
- Auth in Next.js
- Client-side navigation
- Cross-domain requests
- Ingress configuration
- Global CSS
- Reusable header component
- Sign up/in pages

---

## Section 12: Code Sharing and Reuse Between Services
**Duration:** 11 lectures • 52min

Creating shared libraries:
- NPM package creation
- Publishing to NPM
- Updating shared code
- Versioning strategies
- Common middleware
- Common error handling

---

## Section 13: Create-Read-Update-Destroy Server Setup
**Duration:** 26 lectures • 2hr 28min

Building the tickets service:
- Tickets service setup
- Route handlers
- Request validation
- Creating tickets
- Fetching tickets
- Updating tickets
- Testing CRUD operations
- Authorization rules

---

## Section 14: NATS Streaming Server - An Event Bus Implementation
**Duration:** 23 lectures • 2hr 57min

Event-driven architecture:
- NATS Streaming overview
- Installing NATS
- Publishing events
- Subscribing to events
- Queue groups
- Manual acknowledgment
- Client health checks
- Event redelivery
- Durable subscriptions

---

## Section 15: Connecting to NATS in a Node JS World
**Duration:** 17 lectures • 1hr 22min

NATS client implementation:
- Connecting to NATS
- Publishing from services
- Event structure
- TypeScript event typing
- Reusable event publishing
- Abstract publisher class

---

## Section 16: Managing a NATS Client
**Duration:** 19 lectures • 1hr 37min

Client lifecycle management:
- Singleton client
- Graceful shutdown
- Reconnection logic
- Connection monitoring
- Error handling
- Testing with NATS

---

## Section 17: Cross-Service Data Replication In Action
**Duration:** 28 lectures • 2hr 44min

Data synchronization:
- Orders service
- Order status flow
- Optimistic concurrency control
- Version numbering
- Mongoose version plugin
- Event-driven updates
- Data consistency patterns

---

## Section 18: Understanding Event Flow
**Duration:** 6 lectures • 30min

Event architecture analysis:
- Event flow diagrams
- Service dependencies
- Event ordering
- Failure scenarios
- Recovery strategies

---

## Section 19: Listening for Events and Handling Concurrency Issues
**Duration:** 48 lectures • 4hr 13min

Concurrency management:
- Concurrency problems
- Version-based solutions
- Mongoose plugins
- Testing concurrency
- Event ordering
- Transaction patterns
- Pessimistic vs optimistic locking
- Distributed locks

---

## Section 20: Worker Services
**Duration:** 19 lectures • 1hr 36min

Background job processing:
- Expiration service
- Bull.js job queue
- Redis setup
- Job scheduling
- Delayed jobs
- Job completion events
- Worker patterns

---

## Section 21: Handling Payments
**Duration:** 31 lectures • 2hr 40min

Payment integration:
- Stripe setup
- Payments service
- Stripe API
- Creating charges
- Payment validation
- Order completion
- Receipt handling
- Testing payments

---

## Section 22: Back to the Client
**Duration:** 21 lectures • 1hr 43min

Frontend completion:
- Ticket listing
- Ticket details
- Order creation
- Payment form
- Stripe.js integration
- Order display
- Real-time updates

---

## Section 23: CI/CD
**Duration:** 30 lectures • 2hr 17min

Deployment pipeline:
- GitHub Actions setup
- Test workflow
- Build workflow
- Docker image publishing
- Kubernetes deployment
- DigitalOcean Kubernetes
- Domain configuration
- SSL certificates
- Production deployment

---

## Section 24: [Appendix A] - Basics of Docker
**Duration:** 46 lectures • 3hr 3min

Docker fundamentals:
- Docker overview
- Docker CLI
- Building images
- Dockerfile syntax
- Image layers
- Container lifecycle
- Volumes
- Docker Compose
- Multi-container apps
- Networking

---

## Section 25: [Appendix B] - Basics of Typescript
**Duration:** 75 lectures • 5hr 41min

TypeScript fundamentals:
- TypeScript setup
- Type annotations
- Type inference
- Arrays and tuples
- Interfaces
- Classes
- Generics
- Type guards
- Decorators
- Advanced types
- Configuration

---

## Section 26: Bonus!
**Duration:** 1 lecture • 1min

Course completion:
- Bonus content and resources

---

## Technologies Covered

- **Frontend:** React, Next.js, Server-Side Rendering
- **Backend:** Node.js, Express, TypeScript
- **Database:** MongoDB, Redis
- **Event Bus:** NATS Streaming Server
- **Payments:** Stripe
- **Containerization:** Docker
- **Orchestration:** Kubernetes
- **CI/CD:** GitHub Actions
- **Cloud:** DigitalOcean, Google Cloud
- **Testing:** Jest, Supertest

---

## Key Features Built

1. **Microservices Architecture** - Multiple independent services
2. **Event-Driven Communication** - NATS Streaming
3. **Authentication Service** - JWT-based auth
4. **Tickets Service** - CRUD operations
5. **Orders Service** - Order management
6. **Payments Service** - Stripe integration
7. **Expiration Service** - Job scheduling
8. **Shared Library** - NPM package for common code
9. **Docker Containers** - Containerized services
10. **Kubernetes Deployment** - Production orchestration

---

## Projects Built

1. **Mini Blog App** - First microservices project
2. **Ticketing Platform** - Full E-Commerce application
   - User authentication
   - Ticket creation and listing
   - Order management
   - Payment processing
   - Real-time updates

---

## Learning Path

### Week 1-2: Fundamentals (Sections 1-4)
- Microservices concepts
- Mini app project
- Docker basics
- Kubernetes introduction

### Week 3-4: Core Services (Sections 5-10)
- Architecture design
- Error handling
- Database modeling
- Authentication
- Testing

### Week 5-6: Frontend & Events (Sections 11-16)
- Next.js integration
- Code sharing
- NATS Streaming
- Event publishing

### Week 7-8: Advanced Topics (Sections 17-22)
- Data replication
- Concurrency
- Worker services
- Payments
- Client completion

### Week 9: Deployment (Section 23)
- CI/CD pipeline
- Production deployment

### Week 10: Appendices (Sections 24-25)
- Docker deep dive
- TypeScript mastery

---

## Resources

- [Docker Documentation](https://docs.docker.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [NATS Documentation](https://docs.nats.io/)
- [Next.js Documentation](https://nextjs.org/docs)
- [Stripe Documentation](https://stripe.com/docs)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [MongoDB Documentation](https://docs.mongodb.com/)
