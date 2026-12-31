# django-blog-platform
Modern full-stack blog and CMS built with Django, featuring role-based access, comments, categories, and full-text search.
A clean, full-stack blogging and content publishing web application built with Django. Users can register, create, edit, and delete blog posts, organize content with categories/tags, and engage through comments.

---

## Features

- **User Authentication:** Sign up, log in, log out, and manage user profiles.
- **Post Management (CRUD):** Create, read, update, and delete blog posts with rich text or Markdown support.
- **Categories & Tags:** Organize and filter articles by topic.
- **Comments System:** Authenticated users can leave comments on published posts.
- **Search & Pagination:** Search posts by title or content with paginated article feeds.
- **Admin Dashboard:** Built-in Django Admin panel for moderating posts, users, and comments.

---

## Tech Stack

- **Backend:** Python 3.x, Django 5.x
- **Frontend:** HTML5, CSS3, Bootstrap 5 (Django Templates)
- **Database:** SQLite (Development) / PostgreSQL (Production-ready)

---

## Project Structure

```text
django-blog-platform/
├── blog/                   # Main blog application (models, views, urls, templates)
├── users/                  # User authentication and profile management
├── config/                 # Project settings, root URLs, WSGI/ASGI config
├── media/                  # User-uploaded images (avatars, post thumbnails)
├── static/                 # Custom CSS, JS, and static assets
├── templates/              # Base HTML templates
├── manage.py               # Django CLI utility
└── requirements.txt        # Python dependencies
```

---

## Getting Started

### Prerequisites

- Python 3.10+
- `pip` and `virtualenv`

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com<your-username>/django-blog-platform.git
   cd django-blog-platform
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   Create a `.env` file in the root directory and add:
   ```env
   SECRET_KEY=your-secret-key-here
   DEBUG=True
   ALLOWED_HOSTS=127.0.0.1,localhost
   ```

5. **Apply database migrations**
   ```bash
   python manage.py migrate
   ```

6. **Create a superuser (for Admin access)**
   ```bash
   python manage.py createsuperuser
   ```

7. **Run the development server**
   ```bash
   python manage.py runserver
   ```
   Open your browser and visit `http://127.0.0`.

---

## Screenshots

*(Add screenshots of your home feed, post detail page, and create-post editor here)*

```markdown
![Home Page](docs/screenshots/home.png)
```

---

## Future Improvements

- [ ] Add Markdown live preview editor
- [ ] Implement post likes/bookmarks and reading time estimates
- [ ] Add REST API endpoints using Django REST Framework
- [ ] Containerize with Docker for production deployment

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
