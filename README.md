# Alfa Mart

A multi-vendor e-commerce site built with Django. Vendors sign up, manage their own products and see their orders. Customers browse by category, search, and pay by card (Stripe) or cash on delivery.

## Run it locally

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
export DJANGO_SECRET_KEY="any-long-random-string"
export DJANGO_DEBUG=True
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Then open http://127.0.0.1:8000. Add categories at `/admin/`, and sign up as a vendor at `/vendor/become-vendor/`.

For card payments, also set `STRIPE_PUB_KEY` and `STRIPE_SECRET_KEY` to your own Stripe test keys. For email, set `EMAIL_HOST_USER` and `EMAIL_HOST_PASSWORD`.

## Licence

All rights reserved. You're welcome to read the code, but please ask before using it. See [LICENSE](LICENSE).
