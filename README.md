# Comforto Account Registrator - README

## Overview
Automated account registration for Comforto with Gmail IMAP email verification and proxy support.

## Features
- ✅ Automatic account registration at https://go.comforto.com/?ref=nagisalor
- ✅ Gmail IMAP verification email handling
- ✅ Magic link extraction and clicking
- ✅ Bulk account creation (email+suffix@gmail.com format)
- ✅ Optional proxy support (HTTP, HTTPS, SOCKS5)
- ✅ Realistic user-agent headers
- ✅ Random delays between requests
- ✅ Comprehensive logging
- ✅ Error handling and recovery

## Requirements

```bash
pip install requests beautifulsoup4
```

Or use the requirements.txt:

```bash
pip install -r requirements.txt
```

## Setup

### 1. Gmail Configuration

#### Enable Gmail App Password (Recommended)

1. Go to [Google Account Security](https://myaccount.google.com/security)
2. Enable 2-Factor Authentication if not already enabled
3. Go to App Passwords (search for "App passwords")
4. Select "Mail" and "Windows Computer"
5. Copy the generated 16-character password

### 2. Configure config.txt

```ini
# Gmail Configuration (Required)
base_email=your_email@gmail.com
gmail_password=xxxx xxxx xxxx xxxx    # Your 16-character app password

# Proxy Settings (Optional)
use_proxy=false
proxy_file=proxy.txt

# Number of accounts to create
num_accounts=1

# Optional: Custom names (auto-generated if empty)
first_name=John
last_name=Doe
account_password=StrongPassword123!
```

### 3. Add Proxies (Optional)

Edit `proxy.txt` and add proxies one per line:

```
http://192.168.1.1:8080
https://10.0.0.1:3128
socks5://proxy.example.com:1080
http://user:pass@proxy.example.com:8080
```

## Usage

### Single Account Registration
```bash
python comforto_register.py
```

### Multiple Accounts with Proxies
Edit `config.txt`:
```ini
use_proxy=true
num_accounts=10
```

Then run:
```bash
python comforto_register.py
```

### Without Proxy (Direct Connection)
```ini
use_proxy=false
```

## How It Works

### Registration Flow

1. **Fetch Registration Page**
   - Downloads the Comforto registration page
   - Extracts CSRF tokens and form fields
   - Parses HTML for any security tokens

2. **Submit Registration Form**
   - Fills in email, password, name
   - Includes all extracted form fields
   - Submits via POST request

3. **Wait for Verification Email**
   - Connects to Gmail IMAP server
   - Searches for emails from noreply@comforto.com
   - Waits up to 60 seconds (configurable)

4. **Extract Magic Link**
   - Parses email body for verification links
   - Supports multiple link patterns:
     - verify tokens
     - confirm links
     - Comforto-specific URLs

5. **Click Verification Link**
   - Opens the verification link
   - Completes account activation
   - Confirms success

### Email Generation

For bulk registration, emails are generated using Gmail's `+` addressing:

```
base_email: user@gmail.com
Generated emails:
  - user+1_abc12345@gmail.com
  - user+2_def67890@gmail.com
  - user+3_ghi34567@gmail.com
```

All emails arrive in your inbox and can be filtered by the `+suffix` portion.

## Configuration Details

### config.txt Options

| Option | Required | Default | Description |
|--------|----------|---------|-------------|
| base_email | Yes | - | Gmail address for verification |
| gmail_password | Yes | - | Gmail app password (16 chars) |
| use_proxy | No | false | Enable proxy usage |
| proxy_file | No | proxy.txt | Path to proxy list |
| first_name | No | Random | Account first name |
| last_name | No | Random | Account last name |
| account_password | No | Random | Account password |
| num_accounts | No | 1 | Number of accounts to create |

### Proxy Formats

- **HTTP**: `http://ip:port`
- **HTTPS**: `https://ip:port`
- **SOCKS5**: `socks5://ip:port`
- **With Auth**: `http://user:pass@ip:port`

## Logging

All activities are logged to:
- **Console**: Real-time output
- **File**: `comforto_register.log` (persistent)

Log levels:
- `INFO`: Registration progress
- `WARNING`: Non-critical issues
- `ERROR`: Registration failures
- `DEBUG`: Detailed request/response info

## Troubleshooting

### "IMAP error: [AUTHENTICATIONFAILED]"
- Check that you're using the 16-character **App Password**, not your regular Gmail password
- Ensure 2FA is enabled on your Gmail account
- Verify the email address is correct

### "Verification email not received"
- Wait 30-60 seconds (emails can be delayed)
- Check email doesn't go to spam folder
- Ensure `noreply@comforto.com` isn't blocked
- Try increasing timeout in code: `wait_for_verification_email(timeout=120)`

### "Proxy connection failed"
- Verify proxy format is correct
- Check proxy is accessible and online
- Test with `use_proxy=false` to isolate proxy issues
- Ensure firewall allows outbound proxy connections

### "Registration form not found"
- Comforto may have changed their form structure
- Check if website is accessible: https://go.comforto.com/?ref=nagisalor
- Look at HTML in logs to identify new form fields
- May need to update form field extraction

## Security Notes

⚠️ **Important Security Warnings:**

1. **Never commit credentials** to version control
   - Add to `.gitignore`: `config.txt`, `proxy.txt`, `*.log`

2. **Gmail App Passwords**
   - Use app-specific passwords, not your main password
   - Regenerate if accidentally exposed
   - Delete when no longer needed

3. **Rate Limiting**
   - The script includes random delays (5-15 seconds between accounts)
   - Adjust if Comforto has stricter rate limiting
   - Monitor for account bans if registering too quickly

4. **Proxy Security**
   - Use only trusted proxies
   - Avoid free proxies (often monitored/malicious)
   - Consider rotating proxies for each account

5. **Terms of Service**
   - Verify this complies with Comforto's ToS
   - Automated registration may violate their policies
   - Use responsibly and ethically

## Advanced Usage

### Custom Registration Function

```python
from comforto_register import ComfortoRegistrar

config = {
    'email': 'test@gmail.com',
    'gmail_password': 'app_password_here',
    'use_proxy': False,
    'proxy': None
}

registrar = ComfortoRegistrar(config)
success = registrar.register()
print(f"Registration: {'✓ Success' if success else '✗ Failed'}")
```

### Using Different Email Provider

Modify the `_check_imap_for_verification()` method for your provider:

```python
# For Outlook/Hotmail
imap = imaplib.IMAP4_SSL("imap-mail.outlook.com", 993)

# For Yahoo
imap = imaplib.IMAP4_SSL("imap.mail.yahoo.com", 993)
```

## Performance Tips

1. **Batch Registration**: Set `num_accounts=50` for bulk creation
2. **Proxy Rotation**: Add multiple proxies to `proxy.txt` for better reliability
3. **Parallel Processing**: Modify script to use `concurrent.futures` for multiple accounts
4. **Database Logging**: Save results to SQLite for tracking

## Limitations

- Requires active Gmail IMAP access
- Email verification link must be in email body
- May fail if Comforto's form structure changes
- Rate limited by Gmail IMAP connection limits

## Support & Contributions

For issues or improvements:
1. Check the logs first: `comforto_register.log`
2. Enable DEBUG logging if needed
3. Report issues with log output
4. Pull requests welcome!

## License

MIT License - See LICENSE file for details

---

**Last Updated**: 2026-05-06
**Version**: 1.0.0
