# Daylight

Daylight is a Flask application that serves the responsive productivity dashboard and stores tasks, habits, and goals in SQLite.

## Run locally on Windows

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000). The database is created as `daylight.sqlite3` beside `app.py` and is seeded with sample dashboard data on first run. Set the `PORT` environment variable to use a different port.

## Tests

```powershell
python -m unittest -v
```

## Deploy to EC2

The GitHub Actions workflow deploys on pushes to `main` and can also be started manually from the Actions tab. It runs the unit tests, then uploads the app and restarts it as a `systemd` service using Gunicorn. The SQLite database is excluded from uploads so it persists between deployments.

Configure these repository Actions secrets:

- `EC2_HOST`: the instance's public DNS name or IPv4 address
- `EC2_USER`: the SSH username (for example, `ec2-user`)
- `EC2_SSH_KEY`: the OpenSSH-format private key

Also configure this repository Actions variable:

- `EC2_HOST_KEY_SHA256`: the instance's verified ED25519 SSH host-key fingerprint, including the `SHA256:` prefix. Verify the fingerprint through a trusted source before adding it; the workflow refuses to connect if it does not match.

The EC2 instance must have Python 3, `venv`, `systemd`, `curl`, and `sudo` available. Allow inbound TCP port 8000 in the instance's security group from the client IPs that need access, and allow SSH from the GitHub Actions runner. After deployment, the app is available at `http://<EC2_HOST>:8000`.
