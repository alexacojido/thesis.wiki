# MediTrakk

**A [brief, one-sentence description of the project's purpose].**

## 1. Introduction

*   **1.1. Overview:** MediaTrakk aims to solve waiting in queue for one location and allows for easier access for the patient to view their records, and admin to manage patients.
*   **1.2. Background/Motivation:** We chose this topic as we've experienced first hand how hard it is to wait in line. There are other solutions out there but their limitation is that they cost a lot.
*   **1.3. Scope:** This project includes Clearly define what the project includes and, importantly, what it *doesn't* include. This helps set expectations.

## 2. Technical Design

*   **2.1. Architecture:** Describe the overall architecture of the application. This could include:
    *   **Frontend:** Explain the use of Next.js, including key features like server-side rendering (SSR), static site generation (SSG), API routes, and any other relevant Next.js features you utilized.
    *   **Backend (if applicable):** If you're using a backend (e.g., a database, API), describe its architecture and technologies used (e.g., Node.js with Express, serverless functions, database type). If you're using a headless CMS or other external service, explain how it integrates.
    *   **Data Flow:** Briefly explain how data flows through the application. Diagrams can be very helpful here (embed images directly in the wiki or link to them).
*   **2.2. Technology Stack:** List all technologies used, including versions:
    *   Next.js 15.1.6
    *   React ^18.0.0
    *   Node.js 22.11.0
    *   Tailwind CSS 3.4.1
    *   ShadCN
    *   Database: Supabase
    *   Deployment platform: Vercel
*   **2.3. Key Components and Features:** Describe the most important components and features of your application. Explain their purpose and how they work. This could include:
    *   Authentication/Authorization (if implemented)
    *   Data fetching strategies
    *   State management (e.g., Context API, Redux, Zustand)
    *   UI components and design system
*   **2.4. Data Model (if applicable):** If you're working with a database or structured data, describe the data model (e.g., database schema, data structures).

## 3. Implementation Details

*   **3.1. Project Setup:** Provide instructions on how to set up the project locally. This should include:
    *   Prerequisites: node
    *   clone the repository: use github desktop
    *   install dependencies: `npm install`
    *   run the development server: `npm run dev`
*   **3.2. Code Structure:** Briefly explain the project's directory structure. This helps others navigate the codebase.
*   **3.3. Key Code Examples:** Include snippets of important code to illustrate key concepts or functionalities. Explain what the code does. Keep these concise and focused.
*   **3.4. Testing (if applicable):** Describe any testing you performed (e.g., unit tests, integration tests, end-to-end tests).

## 4. Deployment

*   The application is deployed via Vercel. https://thesis-one-pi.vercel.app

## 5. Future Work

*   Discuss potential future improvements or extensions to the project. This shows you've thought about the project's long-term potential.

## 6. Conclusion

*   Summarize the project's achievements and contributions.

## 7. References (Optional but Recommended)

*   List any academic papers, articles, or other resources you consulted during the project.

### Example Code Block

```javascript
// Example code snippet
function greet(name) {
  return `Hello, ${name}!`;
}

console.log(greet("World")); // Output: Hello, World!