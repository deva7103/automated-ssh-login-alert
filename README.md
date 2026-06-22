# SSH Login Alert

A lightweight Bash script that monitors `/var/log/auth.log` for failed SSH login attempts and warns you when the count exceeds a threshold.

## Features

- Parses the system auth log for failed password attempts
- Prints the total count of failed SSH logins
- Issues a warning if the count exceeds **10 attempts**

## Requirements

- Linux system with `/var/log/auth.log` (Debian/Ubuntu-based distros)
- Bash shell
- Read access to `/var/log/auth.log` (may require `sudo`)

## Usage

```bash
chmod +x ssh_alert.sh
sudo ./ssh_alert.sh
```

### Example Output

```
Failed ssh login attempts : 3
```

If the threshold is exceeded:

```
Failed ssh login attempts : 15
WARNING: MORE THAN 10 LOGIN ATTEMPTS
```

## How It Works

```
/var/log/auth.log
       │
       ▼
grep "Failed password"   ← filters failed SSH attempts
       │
       ▼
wc -l                    ← counts matching lines
       │
       ▼
if count > 10 → print WARNING
```

## Customization

| Variable | Default | Description |
|----------|---------|-------------|
| `LOG` | `/var/log/auth.log` | Path to the auth log file |
| Threshold | `10` | Number of failures before alert |

To change the log path or threshold, edit these lines in the script:

```bash
LOG="/var/log/auth.log"   # change log path here
if [ "$FAILED" -gt 10 ]   # change threshold here
```

## Notes

- On **RHEL/CentOS/Fedora** systems, the log file is `/var/log/secure` — update the `LOG` variable accordingly.
- For continuous monitoring, consider running this script as a **cron job**:
  ```bash
  # Run every hour
  0 * * * * /path/to/ssh_alert.sh >> /var/log/ssh_alert.log 2>&1
  ```

## License

MIT
