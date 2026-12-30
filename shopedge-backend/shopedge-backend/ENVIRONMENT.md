# Local configuration

Razorpay, database passwords and the JWT signing value are loaded from environment variables. No shared Razorpay key was rotated.

Copy `.env.example` to `.env` in this backend directory and enter your existing development values privately. Start Spring from this directory so its optional `.env` import resolves correctly. Environment variables supplied by your IDE or host also work. Docker Compose reads this directory's `.env` automatically.

Keep `MYSQL_ROOT_PASSWORD` and `SPRING_DATASOURCE_PASSWORD` consistent with the existing Docker database. `DB_PASSWORD` is the password for the local database configured in application.properties. Never commit `.env`, credential CSV files or private setup notes.

For the original React frontend, copy its `.env.example` to `.env.local` and set `REACT_APP_RAZORPAY_KEY_ID` to the existing public test key ID. Compose passes that public ID at build time. The API secret must remain exclusively in the backend; never put it in a `REACT_APP_` variable.

Moving a previously exposed credential out of the current source does not remove Git history, forks or existing copies. The shared key remains unchanged at the owner's explicit request. Rotate it across all dependent projects when the owner is ready.
