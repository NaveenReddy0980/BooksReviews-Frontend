Book Reviews Frontend
Welcome! This is the frontend for our Book Reviews app, where users can browse, add, edit, and review books. It’s designed to be simple, stylish, and easy to use. Here’s everything you need to know to get it running.
What It Does
This frontend is the user-friendly face of our app. It lets you:

Explore Books: View your own books or details of any book with reviews.
Manage Books: Add new books or edit/delete ones you’ve added.
Write Reviews: Add, update, or delete reviews for books.
Navigate Smoothly: Use a navbar with links to key pages and a profile showing your initial.
Log In/Sign Up: Access personal features after logging in or creating an account.

It connects to our backend (http://localhost:5000) to fetch and save data.
Tech Stack

React: Builds interactive pages.
React Router: Manages navigation (e.g., /my-books, /add-book).
Axios: Talks to the backend API.
Tailwind CSS: Keeps the design clean and responsive.
Lucide-React: Provides icons for the navbar.
localStorage: Stores login info (token and user details).

Setup Guide
Let’s set up the frontend on your computer!
Prerequisites

Node.js: Version 14 or higher.
Git: To clone the project.
Backend: The Book Reviews backend running at http://localhost:5000.

Steps

Clone the Project:git clone <your-repo-url>
cd book-reviews-frontend


Install Dependencies:npm install

This installs React, React Router, Axios, Tailwind CSS, and Lucide-React.
Start the App:npm start

The app opens at http://localhost:3000 in your browser.
Test It:Sign up or log in, then try adding a book, viewing your books, or writing a review. Ensure the backend is running!

Project Structure

src/components/: Reusable UI components.
Button.js: Custom button for consistent styling (used in forms, navbar).
Input.js: Custom input for forms (used in login, signup, book forms).
Navbar.js: Shows logo, navigation, and a profile dropdown with user’s initial and logout.
MyBooks.js: Lists your books with edit/delete options.
BookDetails.js: Shows a book’s details and reviews.
AddBook.js: Form to add a new book.
Edit.js: Form to edit a book (also called EditBook).
Login.js: Form to log in.
Signup.js: Form to create an account.
Home.js: Welcome page.


src/App.js: Defines routes (e.g., /my-books, /add-book).
src/index.css: Sets up Tailwind CSS and global styles.

Pages and Features

Home (/): Welcome page for all users.
Login (/login): Log in to access personal features.
Signup (/signup): Create a new account.
My Books (/my-books): View books you’ve added, with links to edit or delete.
Book Details (/book-details/:id): See a book’s info and reviews.
Add Book (/add-book): Add a new book (title, author required).
Edit Book (/edit-book/:id): Update a book you added.

How It Works

Navigation: The Navbar shows “Add Book”, “My Books” (if logged in), and a profile badge with your initial (e.g., “J” for John). Clicking the badge shows a “Logout” option.
Authentication: Stores token and user (with _id, name) in localStorage. Unauthenticated users are redirected to /login.
Forms: Use Input and Button components for consistent look and feel in AddBook, Edit, Login, and Signup.
API Calls: Axios fetches/sends data to the backend (e.g., POST /api/books).
Styling: Tailwind CSS ensures a clean, responsive design.

API Integration
The frontend uses these backend endpoints (http://localhost:5000):

Books:
GET /api/books/mybooks: Get your books.
POST /api/books: Add a book.
PUT /api/books/:id: Update a book.
DELETE /api/books/:id: Delete a book.
GET /api/books/:id: Get book details.
GET /api/books/:id/reviews: Get book reviews.


Reviews:
POST /api/reviews: Add a review.
PUT /api/reviews/:id: Update a review.
DELETE /api/reviews/:id: Delete a review.


Authentication:
POST /api/auth/login: Log in to get a token.
POST /api/auth/signup: Create a new account.



Most requests need an Authorization: Bearer <token> header.
Troubleshooting

App Won’t Start: Ensure PORT=3000 is free or run npm start again.
API Errors: Verify the backend is running at http://localhost:5000 and token is in localStorage.
Login Redirects: Unauthenticated users are sent to /login for protected pages like /my-books.
Styling Issues: Check Tailwind CSS setup in index.css and tailwind.config.js.

Future Ideas

Add pagination for long book/review lists.
Use toast notifications (e.g., react-toastify) for actions like adding a book.
Enhance accessibility with more ARIA attributes.
Add a search feature to find books.

Contributing
Want to improve the app? Fork the repo, make changes, and submit a pull request with a clear description.
Contact
Questions? Open an issue or reach out to the team. Happy coding!
