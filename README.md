# Cloudanry Demo

A simple **Django project** demonstrating integration with **Cloudinary** for image storage and management.

This project is designed for learning and experimentation purposes. It uses environment variables to keep API keys secure.

---

## Features

- Django project structure
- Cloudinary integration using `CloudinaryField`
- Image uploads from Django admin
- Environment variable configuration for API keys
- SQLite database for quick setup
- Safe for pushing to GitHub (keys are excluded)

---

## Setup Instructions

1. **Clone the repository**

```bash
git clone https://github.com/yourusername/cloudanry-demo.git
cd cloudanry-demo


python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows


pip install -r requirements.txt


CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

python manage.py migrate

