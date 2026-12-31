
**Repository:** [SaveSimple – Original Project](https://github.com/kennethphammm/SaveSimple)

---
# SaveSimple — Personal Finance & Budgeting Application

**Technologies:** Flutter, Dart, Firebase Authentication, Cloud Firestore, SharedPreferences, FL Chart

## Overview

SaveSimple is a personal finance and budgeting application developed as a university senior project. The application was designed to help users organize their finances, track expenses, prioritize spending categories, and work toward personal financial goals.

The project also included an AI chatbot concept intended to provide users with accessible financial guidance and budgeting recommendations.

## Key Features

### 1. User Authentication and Profiles
- Created user registration and login functionality using Firebase Authentication.
- Stored user profile information in Cloud Firestore.
- Retrieved user-specific profile information for display within the application.

### 2. Financial Questionnaire
- Collected users' income and financial goals.
- Captured savings goal amounts and target timeframes.
- Collected spending-category priorities.
- Structured questionnaire responses using Dart data models.
- Stored and retrieved questionnaire responses through Cloud Firestore.

### 3. Expense Tracking
- Built expense-entry functionality to record expense names, categories, amounts, and dates.
- Organized expenses into categories such as groceries, transportation, entertainment, shopping, and bills.
- Implemented weekly, monthly, and yearly expense-tracking interfaces.
- Used FL Chart to display spending patterns and summaries.

### 4. Chatbot Interface and AI Project Concept
- Developed a chatbot interface where users could enter financial questions.
- The original project requirements envisioned an AI-powered assistant that could provide financial guidance, discuss savings goals, and help users explore budgeting options.
- The chatbot interface supports local message entry and display.

**Implementation note:** The available source code confirms the chatbot interface, but does not establish a completed connection to a generative AI model. AI-generated responses and backend chatbot functionality should therefore be considered planned or unverified rather than completed features.

## Technical Contributions

My documented development responsibilities focused on the application's backend data-management and user functionality, including:

- Implementing Firebase Authentication functionality.
- Creating user data models for profile information.
- Developing questionnaire data models for financial information.
- Implementing Firestore operations to store and retrieve user questionnaire responses.
- Supporting the collection and organization of financial information for personalized budgeting features.

## Technology Stack

| Technology | Purpose |
|---|---|
| Flutter / Dart | Mobile application development |
| Firebase Authentication | User registration and login |
| Cloud Firestore | User profiles and questionnaire storage |
| SharedPreferences | Local application settings |
| FL Chart | Financial data visualization |
| Intl | Date formatting and expense organization |

## Project Scope and Limitations

SaveSimple was developed as a collaborative university senior class project. Its original requirements included AI-assisted financial guidance, but the available implementation does not verify a working LLM integration.

The current chatbot implementation demonstrates the user interface rather than a complete conversational AI workflow. This distinction is important when evaluating the project's implemented functionality.

## Project Purpose

SaveSimple explored how application development, structured financial information, and accessible user interfaces could support more organized personal budgeting and financial goal planning.
