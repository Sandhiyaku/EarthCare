# EarthCare
A comprehensive web-based platform designed to facilitate efficient waste management. It includes three dedicated consoles:
- **Admin Console**: For assigning tasks and overseeing the operations.
- **User Console**: For users to schedule garbage pickup.
- **Collector (Worker) Console**: For field workers to view and complete assigned tasks.

## Deployment on Vercel
This project is configured to run on Vercel using the `@vercel/python` runtime. A `vercel.json` file is included at the root to handle routing and serverless function configuration for the Flask application.

### Important Note on Database
This project uses SQLite (`earthcare.db`) for its database. When deployed on a serverless environment like Vercel, the filesystem is ephemeral and read-only. Data written to the database during runtime will not persist across different requests or invocations. For a production deployment, it is recommended to migrate to a hosted database solution like PostgreSQL (e.g., Supabase, Neon) or MongoDB.

## Running Locally
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Initialize database (if needed):
   ```bash
   python setup_database.py
   ```
3. Run the Flask server:
   ```bash
   python app.py
   ```
The app will be available at `http://127.0.0.1:5000/`.
