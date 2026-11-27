# smartdrive (SmartDrive)

**SmartDrive** — a Flask web application for buying and selling cars online.
Users can browse listings, view car details, register/login, post listings,
message sellers, and manage their own listings.

## Features

- Browse and search car listings
- Car detail pages with images
- User registration and login (password hashing)
- Email verification flow
- Post / edit / manage your own listings
- Messaging between buyers and sellers
- Image uploads

## Tech stack

- Python 3 / Flask
- SQLite (via `db.py`)
- Werkzeug for password hashing and secure uploads
- Email via `email_utils.py`

## Setup

```sh
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 app.py
```

## Azure deployment

Includes `startup.sh` for Azure App Service deployment.

## Project

Source: <https://github.com/ashrufr/smartdrive>
