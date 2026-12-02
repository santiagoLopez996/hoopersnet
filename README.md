
<p align="center">
  <img src="public/fotos/BocetoLogoTransparente.png" width="220" alt="HoopersNet logo">
</p>

<h1 align="center">HoopersNet</h1>

<p align="center">
  Connecting Basketball Talent with Opportunities
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black">
</p>

---

## Overview

HoopersNet is a full-stack web application designed
to increase the visibility of basketball players in
Colombia and connect them with coaches, scouts and
recruiters.

The platform provides an environment where players can
create sports profiles, share basketball videos,
participate in challenges and showcase their abilities.

Recruiters can discover players, filter profiles and
send contact requests to potential athletes.

The application integrates frontend development,
cloud databases, authentication, media storage and
serverless backend services.

---

## Motivation

Many basketball players in Colombia face difficulties
when trying to access recruitment opportunities and
gain visibility outside their local communities.

HoopersNet was created to address this problem by
providing a digital space where basketball talent can
be discovered independently of geographical barriers.

---

## Main Features

### Player Accounts

- Player registration and authentication.
- Personal and athletic profile management.
- Basketball position and experience information.
- Publication of basketball videos.
- Participation in basketball challenges.
- Points and ranking system.
- Management of recruitment contact requests.

### Recruiter Accounts

- Recruiter registration and authentication.
- Professional profile management.
- Player discovery and exploration.
- Filtering by name, city, position and playing level.
- Access to player publications.
- Recruitment contact requests.
- Tracking of sent requests.

### Community and Feed

- Basketball video publications.
- Dynamic content feed.
- Video upload progress.
- Content filtering.
- Publication reporting.
- User profile integration.

### Challenges and Gamification

- Creation of basketball challenges.
- Difficulty-based scoring.
- Video submission system.
- Challenge submission review.
- Points allocation.
- Player ranking based on recent and total activity.

---

## System Architecture

```mermaid
flowchart TD
    A[Basketball Players] --> C[Web Application]
    B[Recruiters] --> C

    C --> D[Firebase Authentication]
    C <--> E[Cloud Firestore]
    C <--> F[Firebase Storage]
    C <--> G[Cloud Functions]

    G --> E
    G --> F

    G --> H[Video Upload Management]
    G --> I[Points and Rankings]
    G --> J[Contact Request Processing]

    K[Firebase Hosting] --> C
```

---

## Technologies

| Category | Technologies |
| --- | --- |
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Firebase Cloud Functions |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| Media Storage | Firebase Cloud Storage |
| Hosting | Firebase Hosting |
| Security | Firestore and Storage Security Rules |
| Version Control | Git and GitHub |

---

## Backend Implementation

The application uses Firebase Cloud Functions to
implement server-side operations and business logic.

The backend is developed using Node.js 22 and the
Firebase Admin SDK.

### Cloud Functions

| Function | Responsibility |
| --- | --- |
| `issueVideoUploadTicket` | Authorizes video upload operations |
| `finalizePostUpload` | Finalizes uploaded video publications |
| `submitChallengeAttempt` | Processes challenge submissions |
| `awardChallengePoints` | Updates points after challenge reviews |
| `createContactRevealOnAccept` | Enables contact information sharing after request acceptance |

The server-side architecture supports:

- User role validation.
- Video upload quota management.
- Upload authorization.
- Challenge submission processing.
- Ranking score calculations.
- Recruitment request processing.

---

## Ranking System

HoopersNet implements a ranking system designed to
reward both recent activity and long-term participation.

The ranking score combines recent points and total
accumulated points:

```text
Ranking Score = 0.65 × Recent Points
              + 0.35 × Total Points
```

Recent activity is evaluated within a 15-day window.

This approach gives greater importance to active players
while preserving their accumulated achievements.

---

## Repository Structure

```text
hoopersnet/
├── functions/
│   ├── index.js
│   ├── package.json
│   └── package-lock.json
├── public/
│   ├── css/
│   ├── fotos/
│   ├── html/
│   │   ├── login.html
│   │   ├── feed.html
│   │   ├── perfilJugador.html
│   │   ├── perfilReclutador.html
│   │   ├── registroJugador.html
│   │   ├── registroReclutador.html
│   │   ├── explorarJugadores.html
│   │   ├── retos.html
│   │   └── ...
│   ├── js/
│   │   ├── firebase-init.js
│   │   ├── auth-guard.js
│   │   ├── feed.js
│   │   ├── cargarPerfil.js
│   │   ├── cargarPerfilReclutador.js
│   │   ├── explorarJugadores.js
│   │   ├── retos.js
│   │   ├── puntos.js
│   │   ├── videoUploadQuota.js
│   │   └── ...
│   └── index.html
├── firebase.json
├── firestore.rules
├── firestore.indexes.json
├── storage.rules
└── README.md
```

---

## Getting Started

### Requirements

- Git
- Node.js 22
- npm
- Firebase CLI
- A Firebase project

### Clone the Repository

```bash
git clone https://github.com/santiagoLopez996/hoopersnet.git
cd hoopersnet
```

### Install Firebase CLI

```bash
npm install -g firebase-tools
```

### Install Backend Dependencies

```bash
cd functions
npm ci
cd ..
```

### Firebase Configuration

Create your own Firebase project and configure:

- Firebase Authentication
- Cloud Firestore
- Cloud Storage
- Cloud Functions
- Firebase Hosting

Update the Firebase client configuration in:

```text
public/js/firebase-init.js
```

Associate the repository with your Firebase project:

```bash
firebase login
firebase use --add
```

### Local Development

To serve the frontend locally:

```bash
firebase emulators:start --only hosting
```

To start additional Firebase emulators, configure the
Emulator Suite and connect the client SDKs to the
corresponding local services.

### Deployment

After configuring your Firebase project and reviewing
its security settings:

```bash
firebase deploy
```

Cloud Functions and other Firebase services may require
a billing-enabled project.

---

## Security

The repository includes security configuration files
for Cloud Firestore and Firebase Storage.

```text
firestore.rules
firestore.indexes.json
storage.rules
```

The application also includes authentication guards,
user role validation and server-side upload controls.

These mechanisms are intended to regulate access to
application data and uploaded content.

---

## Future Improvements

- Advanced player recommendation system.
- Improved recruitment analytics.
- Expanded player performance statistics.
- Mobile application.
- Automated backend and frontend testing.
- Continuous integration and deployment.
- Further accessibility and security improvements.

---

## Project Context

HoopersNet is a personal software development project
focused on basketball, technology and talent discovery
in Colombia.

It demonstrates the integration of frontend development,
serverless backend services, cloud databases, media
management and application business logic.

---

## Developer

Santiago Lopez

Mechatronics Engineering Student

Pontificia Universidad Javeriana

Bogotá, Colombia

[GitHub Profile](https://github.com/santiagoLopez996)

---

<p align="center">
  Built to connect talent with opportunities.
</p>
