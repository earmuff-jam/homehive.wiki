# Automatic Payments Reminder System

The primary objective of this system is to send automatic email reminders of the rent dues for each tenant. The system uses github ci to trigger a rental reminder at a fixed schedule. It uses RENTAL_REMINDER_URL to trigger the netlify function which in turn performs the required action. In order to succesfully complete the request netlify requires a NETLIFY_REMINDER_KEY as well.

# Env variables required

SITE_URL
RENTAL_REMINDER_URL (github secret)
NETLIFY_REMINDER_KEY (github secret)
FIREBASE_SERVICE_ACCOUNT (netlify secret)
SECRET_KEY (netlify secret)
