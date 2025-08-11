Task Management System
Build a project management tool with:

- User Management Service: Teams, roles, permissions
- Project Service: Project CRUD, workspace management
- Task Service: Task lifecycle, assignments, dependencies
- Time Tracking Service: Work logs, reporting
- File Storage Service: Document management, version control

This teaches you about complex data relationships across services and proper API design.

1. API Gateway (Entry Point)

- Single entry point for all client requests
- Handles routing, authentication, rate limiting
- Technology: NestJS with Express or Fastify
- Port: 3000

2. User Management Service

- User registration, authentication, profiles
- Team management, roles, permissions
- JWT token generation and validation
- Database: PostgreSQL
- Port: 3001

3. Project Service

- Project CRUD operations
- Workspace management
- Project members and permissions
- Database: PostgreSQL
- Port: 3002

4. Task Service

- Task lifecycle (create, update, complete)
- Task assignments and dependencies
- Task prioritization and categorization
- Database: PostgreSQL
- Port: 3003

5. Time Tracking Service

- Work session logging
- Time reports and analytics
- Productivity metrics
- Database: PostgreSQL
- Port: 3004

6. Notification Service

- Real-time notifications
- Email notifications
- Push notifications
- Database: Redis (for temporary data)
- Port: 3005