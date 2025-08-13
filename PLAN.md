# 12-Week Full-Stack Coding Plan (Java Spring Boot + Angular/React + AWS Free Tier)

This plan covers **3 projects**:
1. Task Manager (Weeks 1–3)
2. E-commerce Prototype (Weeks 4–6)
3. Social Mini-Platform (Weeks 7–12)

---

## **Weeks 1–3 – Project 1: Task Manager**

### **Week 1 – Environment & CRUD Backend**
**Goal:** Fully functional CRUD backend + simple frontend list page.

**Day 1**
- Install Java 17+, Maven/Gradle, Node.js, npm.
- Install Angular CLI or set up React environment.
- Create GitHub repo for Project 1.
- Docs:
  - [Java Install](https://docs.oracle.com/en/java/javase/17/install/overview-jdk-installation.html)
  - [Spring Boot Start](https://spring.io/guides/gs/spring-boot/)
  - [Angular Setup](https://angular.io/guide/setup-local) / [React Getting Started](https://react.dev/learn)

**Day 2**
- Plan data model: `User`, `Task`.
- Draft API endpoints list (CRUD for tasks, auth).
- Docs:
  - [Spring Boot REST Guide](https://spring.io/guides/tutorials/rest/)

**Day 3**
- Generate Spring Boot app via Spring Initializr with Web, JPA, Validation, Security, PostgreSQL.
- Configure local Postgres (Docker optional).
- Docs:
  - [Spring Initializr](https://start.spring.io/)
  - [PostgreSQL Setup](https://www.postgresql.org/docs/current/tutorial-install.html)

**Day 4**
- Implement Task CRUD endpoints.
- Add DTOs, validation, exception handling.

**Day 5**
- Start frontend scaffold (Angular CLI or Create React App).
- Add Task list page fetching data from backend.
- Docs:
  - [Angular HttpClient](https://angular.io/guide/http)
  - [React Axios](https://axios-http.com/docs/intro)

**Day 6**
- Connect frontend to backend with environment variables.
- Commit working CRUD list page.

**Day 7**
- Refactor, clean up, push to GitHub.

---

### **Week 2 – Authentication & Protected Routes**
**Goal:** Secure endpoints and routes with JWT auth.

**Day 1**
- Add JWT-based auth in backend.
- Docs:
  - [Spring Security Guide](https://docs.spring.io/spring-security/reference/servlet/authentication/jwt.html)

**Day 2**
- Implement register/login endpoints.
- Protect `/tasks` endpoints with JWT.

**Day 3**
- Frontend: Create login and register pages.

**Day 4**
- Store JWT in local storage.
- Angular: Use HttpInterceptor; React: Axios interceptor.

**Day 5**
- Protect routes: route guards (Angular) or private routes (React).
- Docs:
  - [Angular Route Guards](https://angular.io/guide/router#milestone-5-route-guards)
  - [React Router Protected Routes](https://reactrouter.com/en/main/start/tutorial)

**Day 6**
- Test full login → CRUD → logout flow.

**Day 7**
- Refactor and push to GitHub.

---

### **Week 3 – AWS Free Tier Deployment**
**Goal:** Backend + frontend hosted on AWS Free Tier.

**Day 1**
- Set up AWS Free Tier account.
- Docs:
  - [AWS Free Tier Overview](https://aws.amazon.com/free/)

**Day 2**
- Create RDS PostgreSQL instance (Free Tier).
- Docs:
  - [RDS PostgreSQL Setup](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.PostgreSQL.html)

**Day 3**
- Deploy backend to Elastic Beanstalk (Free Tier).
- Docs:
  - [EB Java Spring Boot Tutorial](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/java-spring-tutorial.html)

**Day 4**
- Build frontend and host on S3 + CloudFront (Free Tier).
- Docs:
  - [Host Website on S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)

**Day 5**
- Update frontend API URLs to point to deployed backend.

**Day 6**
- Test end-to-end in production.

**Day 7**
- Set up GitHub Actions for CI/CD to AWS.
- Docs:
  - [GitHub Actions](https://docs.github.com/en/actions)
  - [Deploy to AWS from GitHub Actions](https://docs.github.com/en/actions/deployment/deploying-to-your-cloud-provider/deploying-to-amazon-elastic-container-service)

---

## **Weeks 4–6 – Project 2: E-Commerce Prototype**

### **Week 4 – Catalog & Image Uploads**
- Entities: Product, Category, Image.
- Backend: CRUD + pagination/filtering.
- Frontend: Product grid with filters.
- S3 presigned URLs for image upload.

### **Week 5 – Cart & Checkout (Mock)**
- Backend: Cart endpoints, order creation.
- Frontend: Cart store/state, checkout form validation.
- Testing: Backend integration, frontend component tests.

### **Week 6 – Productionize**
- Logging, metrics, CloudWatch alarms.
- Swagger/OpenAPI documentation.
- Staging + prod AWS environments.

---

## **Weeks 7–12 – Project 3: Social Mini-Platform**

### **Week 7 – Design & Auth**
- ERD: User, Profile, Post, Comment, Like, Follow.
- Backend: JWT + refresh tokens, profiles, follow/unfollow.
- Frontend: Feed route, profile route, global auth state.

### **Week 8 – Posts, Comments, Likes, Media**
- Backend: Post/comment CRUD, S3 for media.
- Frontend: Composer, feed list, comments thread.

### **Week 9 – Realtime & Search**
- Backend: WebSocket/SSE notifications, search by username/hashtag.
- Frontend: Live notifications, search UI.

### **Week 10 – Performance & Caching**
- Backend: Redis cache, async tasks for notifications.
- Frontend: Skeleton loaders, memoization.

### **Week 11 – Containers & Scalable Deploy**
- Dockerize backend + frontend.
- Deploy backend to ECS Fargate (Free Tier with low usage).

### **Week 12 – Polish & Portfolio**
- Accessibility, responsiveness, security hardening.
- Document each project with screenshots and architecture diagrams.
- Write blog posts and create demo videos.

---
