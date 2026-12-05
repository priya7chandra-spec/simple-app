# StudyFlow

A simple student task manager built with Next.js. Tasks are saved in the browser using localStorage.

## Run locally

1. Install Node.js (LTS).
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev`.
5. Visit http://localhost:3000.

## Deploy with GitHub and Vercel

1. Create a new GitHub repository.
2. Upload the contents of this folder to the repository (the files inside `simple`, not the outer ZIP).
3. In Vercel, choose **Add New → Project** and import the GitHub repository.
4. Keep the framework preset as **Next.js** and click **Deploy**.

No environment variables or database setup are required for this starter.

## Note

This starter stores tasks only in the current browser on the current device. Clearing browser data removes them, and tasks do not sync between devices. Add authentication and a database such as Supabase before using it for multi-device or school-wide accounts.
