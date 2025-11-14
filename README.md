# LocalCraft Connect

This is a Next.js project built with Firebase and Genkit, designed to connect local artisans with their community.

## Prerequisites

Before you begin, ensure you have the following installed on your local machine:
- [Node.js](https://nodejs.org/) (v18 or later recommended)
- [npm](https://www.npmjs.com/) (or another package manager like yarn or pnpm)

## Getting Started

Follow these steps to get your development environment set up and running.

### 1. Download or Clone the Code

Download the project files from Firebase Studio or clone the repository to your local machine.

### 2. Install Dependencies

Navigate to the project's root directory in your terminal and install the required npm packages.

```bash
npm install
```

### 3. Set Up Environment Variables

This project requires API keys for Firebase and Google AI services to function correctly.

1.  Create a new file named `.env` in the root of your project directory.
2.  Copy the following structure into your `.env` file and replace the placeholders with your actual keys.

```plaintext
# Firebase Configuration
# Found in your Firebase project settings under "General" -> "Your apps" -> "Web app"
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_firebase_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_firebase_app_id

# Google AI (Gemini) API Key
# Get this from Google AI Studio: https://aistudio.google.com/app/apikey
GOOGLE_API_KEY=your_google_api_key
```

**Important**: The `.env` file contains sensitive information. It is listed in `.gitignore` and should never be committed to a public repository.

### 4. Run the Development Servers

The application requires two separate development servers to run concurrently: one for the Next.js frontend and one for the Genkit AI flows.

You'll need two terminals open in VS Code.

**In your first terminal, run the Next.js dev server:**
```bash
npm run dev
```
Your website will be available at [http://localhost:9002](http://localhost:9002).

**In your second terminal, run the Genkit dev server:**
This command starts the Genkit development server and watches for changes in your AI flow files.
```bash
npm run genkit:watch
```

Now your application is fully up and running locally!

## Available Scripts

- `npm run dev`: Starts the Next.js development server on port 9002.
- `npm run genkit:dev`: Starts the Genkit development server once.
- `npm run genkit:watch`: Starts the Genkit development server and automatically restarts it when AI files change.
- `npm run build`: Creates a production-ready build of the Next.js application.
- `npm run start`: Starts the production server (requires a build to be run first).
- `npm run lint`: Lints the codebase for potential errors.
- `npm run typecheck`: Runs the TypeScript compiler to check for type errors.
