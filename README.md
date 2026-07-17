# Simple Social Clone

A lightweight Django-based social networking application for sharing posts and managing groups.

## Features

- **User Accounts** - User registration and authentication
- **Posts** - Create and share posts with markdown support
- **Groups** - Create groups and add members
- **User Profiles** - View user posts and activities
- **Admin Interface** - Django admin for managing content
- **Responsive UI** - Bootstrap 3 for mobile-friendly design

## Tech Stack

- **Backend:** Python, Django 1.11
- **Frontend:** HTML, CSS, Bootstrap 3
- **Database:** SQLite
- **Libraries:** 
  - django-bootstrap3 (Bootstrap integration)
  - misaka (Markdown support)
  - django-braces (View mixins)

## Installation

1. **Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/simple_social_clone.git
cd simple_social_clone
```

2. **Create a virtual environment** (optional but recommended)
```bash
python -m venv venv
source venv/Scripts/activate  # On Windows
# or
source venv/bin/activate  # On macOS/Linux
```

3. **Install dependencies**
```bash
pip install Django==1.11
pip install django-bootstrap3
pip install misaka
pip install django-braces
```

4. **Navigate to project directory**
```bash
cd simple_social_clone/simplesocial
```

5. **Run migrations**
```bash
python manage.py migrate
```

6. **Create a superuser** (for admin access)
```bash
python manage.py createsuperuser
```

7. **Run the development server**
```bash
python manage.py runserver
```

8. **Access the application**
- Application: http://localhost:8000
- Admin: http://localhost:8000/admin

## Project Structure

```
simplesocial/
├── accounts/          # User authentication & profiles
├── groups/            # Group management
├── posts/             # Post creation & display
├── simplesocial/      # Project settings
├── static/            # CSS & JavaScript files
├── templates/         # HTML templates
├── db.sqlite3         # Database
└── manage.py          # Django management script
```

## Usage

### Creating a Post
1. Login to your account
2. Click "New Post"
3. Enter your message (supports markdown)
4. Optionally select a group
5. Click "Post"

### Creating a Group
1. Go to "Groups" section
2. Click "Create Group"
3. Enter group name and description
4. Click "Create"

### Joining a Group
1. Go to "Groups" section
2. Find a group
3. Click "Join Group"

## Admin Panel

Access the Django admin at `/admin` with your superuser credentials to:
- Manage users
- Moderate posts
- Manage groups and memberships
- View site statistics

## Requirements

- Python 3.x
- Django 1.11
- Bootstrap 3

## Contributing

Feel free to fork this project and submit pull requests for any improvements.

## License

This project is open source and available under the MIT License.

## Support

For issues or questions, please open an issue on GitHub.
