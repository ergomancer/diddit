# Diddit

Minimal task-management app that organizes tasks in a custom order of importance calculated along two axis:

- priority
- urgency

![Demo gif](./docs/diddit-demo.gif)

## **[Try it out!](https://didditbyergomancer.vercel.app)**

## Usage

- Create an account.
- Log in.
- Create a task.
- Edit/Delete the task.

## Architecture

Diddit is implemented as a small full-stack application with entirely in Next.js. The backend in implemented as Server Actions. The persistence is provided by PostgreSQL database.

### Tech stack

- **Next.js (App Router)** - `useActionState` and **React Server Actions**. Deployed on **Vercel**
- **shadcn/ui**
- **Tailwind CSS**
- **Zod**
- **PostgreSQL**. Deployed on **Neon**

## Setup Instructions

1. Clone this [repository](https://github.com/ergomancer/diddit)
   `gh repo clone ergomancer/whisper`
   or
   `git clone https://github.com/ergomancer/whisper.git`
2. Navigate into the repository
   `cd diddit`
3. Install packages
   `npm install`
4. Create a database (referred to as `DB: diddit` in this document)
5. Add environment variables in `.env` file in `/` and add:
   1. `DATABASE_URL` - url for `DB: diddit`
   2. `AUTH_SECRET` - secret to be used by Next Auth.
6. Build

   ```bash
   npm run build # build
   npm run start # start server
   ```

7. Visit the app in any browser using the link shown in terminal response.

## Security Considerations

This project is a simplified implementation for learning and demonstration purposes, therefore certain production system standards are neglected:

- Encrypt task texts
- Implement rate limiting to prevent password brute force attempts, protect against DDos and secure the app in general.

## Potential Future Improvements

- Support task self-destruct after expiry
- Repeatable tasks
- Pagination
- Add unit and integration tests
- Improve UI/UX
