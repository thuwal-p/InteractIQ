# InteractIQ
### AI-Powered Web Interaction Analytics Platform

InteractIQ is a full-stack web application designed to help developers understand how users interact with their websites. It tracks and analyses user activity to identify potential usability issues, such as rage clicks and dead clicks, and uses a Large Language Model (LLM) to generate explanations and suggestions based on detected interaction patterns.

The project aims to make website behaviour easier to understand and help developers make informed improvements to user experience.

## Problem Statement

Understanding how users interact with a website can be challenging. Developers may not always be aware of interaction problems, such as unresponsive elements, repeated clicks or unclear interface feedback.

InteractIQ aims to address this by collecting user interaction data, identifying potentially problematic patterns and presenting meaningful insights through a centralised dashboard.

## Objectives

- Track user interactions such as clicks, scrolling and navigation.
- Collect and store interaction data for analysis.
- Detect potential usability issues using rule-based techniques.
- Use AI to explain detected patterns and suggest possible improvements.
- Provide an interactive dashboard for exploring website activity and insights.

## Core Modules

### 1. User Interaction Tracking
A JavaScript tracking script will capture user interactions on a controlled demo website, including mouse clicks, scrolling, navigation and timestamps.

### 2. Backend and Data Management
A Node.js and Express.js backend will handle incoming interaction events, provide REST APIs and store session-related data in MongoDB.

### 3. Behavioural Analysis and Detection
Stored interaction data will be analysed using rule-based techniques to identify patterns such as:
- Rage clicks – repeated clicks on the same element within a short period.
- Dead clicks – clicks that do not trigger an expected interaction.

### 4. AI-Based Insights and Dashboard
A Large Language Model (LLM) will generate explanations and suggestions based on detected interaction patterns. A React-based dashboard will present interaction statistics, detected issues and AI-generated insights.

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| AI Integration | LLM API |
| Version Control | Git, GitHub |

## Future Scope

The project can be extended with more advanced analytical capabilities after the initial implementation.

- **Machine Learning-Based Anomaly Detection:** Explore techniques such as Isolation Forest to identify unusual user interaction patterns using session-level behavioural features.
- **Session Replay:** Reconstruct recorded user sessions to help developers visually understand interaction sequences.
- **Advanced Analytics:** Introduce additional behavioural metrics, visualisations and usability insights.

## Project Status

Currently in the planning and initial development phase.

The initial implementation will focus on building the interaction tracking system, backend infrastructure, rule-based behavioural detection, AI-generated insights and analytics dashboard.

