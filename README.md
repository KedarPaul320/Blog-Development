# Blog Development Project 📝

This is a full-featured blogging platform built with Flask. It allows users to register, log in, create blog posts, edit their own posts, and comment on posts. The application uses SQLite for data storage and provides a modern, responsive interface with Bootstrap and CKEditor for rich text editing.

How it works:
- 👤 Users can register and log in to the platform.
- ✍️ Once logged in, users can create new blog posts and edit only the posts they authored.
- 💬 All users can comment on posts after logging in.
- 🛡️ The admin user (ID=1) has special privileges to delete any post.
- 🖼️ User avatars are displayed using Gravatar based on their email address.
- 🗄️ All data is stored in a local SQLite database (`instance/posts.db`).

A simple and secure way to share thoughts, ideas, and stories online. 🌍

## Features
- User registration and login
- Create, edit, and delete blog posts
- Only post authors can edit their own posts
- Comment on posts (requires login)
- Admin-only actions for post deletion
- Responsive UI with Bootstrap
- Rich text editing with CKEditor
- Gravatar integration for user avatars

## Project Structure
```
Blog Development/
├── forms.py
├── main.py
├── requirements.txt
├── instance/
│   └── posts.db
├── static/
│   ├── assets/
│   ├── css/
│   └── js/
├── templates/
│   ├── about.html
│   ├── contact.html
│   ├── footer.html
│   ├── header.html
│   ├── index.html
│   ├── login.html
│   ├── make-post.html
│   ├── post.html
│   └── register.html
└── .venv/
```

## Setup Instructions
1. Clone the repository or copy the project files.
2. Create a Python virtual environment:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   ```
3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
4. Run the application:
   ```
   python main.py
   ```
5. Access the app at [http://127.0.0.1:5001](http://127.0.0.1:5001)

## Usage
- Register a new user or log in.
- Create new blog posts.
- Edit your own posts using the "Make Changes" button.
- Comment on posts after logging in.
- Admin user (ID=1) can delete any post.

## Notes
- All data is stored in `instance/posts.db` (SQLite).
- Only post authors can edit their posts.
- For production, use a proper WSGI server and secure your secret key.
