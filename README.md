# Internal Communications Platform

An internal communications platform for team collaboration and announcements, enabling targeted messaging through multiple channels.

## Overview

This platform allows organizations to create and manage internal communications campaigns across multiple channels including WhatsApp and email. It features a cohort builder for targeted messaging, campaign management, and delivery tracking.

## Key Features

- **Multi-Channel Support**: Send messages via WhatsApp and email (Mailchimp Mandrill)
- **Cohort Builder**: Create targeted recipient groups based on organizational criteria
- **Campaign Management**: Create, schedule, and manage communication campaigns
- **Campaign History**: Track and analyze past campaigns
- **Authentication & Authorization**: Secure access control for different user roles

## Tech Stack

### Backend
- Java 17+
- Spring Boot 3.x
- Spring Security
- PostgreSQL
- Maven

### Frontend
- Next.js 14+
- React 18+
- TypeScript
- Tailwind CSS

## Project Structure

```
internal-comms-platform/
├── backend/          # Spring Boot backend application
├── frontend/         # Next.js frontend application
├── docs/            # Documentation
└── README.md        # This file
```

## Getting Started

### Prerequisites
- Java 17 or higher
- Node.js 18 or higher
- PostgreSQL 14 or higher
- Maven 3.8+

### Backend Setup
```bash
cd backend
mvn clean install
mvn spring-boot:run
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

## Documentation

Detailed documentation can be found in the `/docs` folder.

## License

Proprietary - Internal Use Only

## Contact

For questions or support, please contact the development team.
