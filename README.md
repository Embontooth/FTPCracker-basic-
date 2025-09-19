# FTP Brute Force Tool

A Python-based FTP brute force tool that attempts to crack FTP credentials using a wordlist attack with multi-threading support.

## Features

- **Multi-threaded**: Uses 30 concurrent threads for faster brute force attacks
- **Colorized output**: Uses colorama for colored terminal output
- **Queue-based**: Efficient password queue management
- **Timeout handling**: 5-second connection timeout to prevent hanging
- **Clean exit**: Stops all threads once credentials are found

## Requirements

- Python 3.x
- Required packages:
  ```
  ftplib (built-in)
  threading (built-in)
  queue (built-in)
  colorama
  ```

## Installation

1. Install the required package:
   ```bash
   pip install colorama
   ```

2. Ensure you have a wordlist file named `wordlist.txt` in the same directory

## Usage

1. Run the script:
   ```bash
   python ftp_brute.py
   ```

2. Enter the target IP address when prompted

3. Enter the username to brute force when prompted

4. The tool will attempt to crack the FTP password using the wordlist

## Wordlist

The tool requires a `wordlist.txt` file containing potential passwords, one per line. You can create your own or download common password lists from security resources.

Example `wordlist.txt`:
```
admin
password
123456
root
ftp
anonymous
guest
```

## Configuration

You can modify the following variables in the script:
- `n_threads`: Number of concurrent threads (default: 30)
- `port`: FTP port to connect to (default: 21)
- Timeout value in the `server.connect()` call (default: 5 seconds)

## Output

- `[!] Trying: <password>` - Currently testing password
- `[+] Found credentials:` - Success message with credentials (in green)
- `[-] wordlist.txt file not found!` - Error if wordlist is missing
- `[!] Brute force completed.` - Process finished

## Important Notes

⚠️ **Legal Disclaimer**: This tool is for educational and authorized testing purposes only. Only use this tool on systems you own or have explicit permission to test. Unauthorized access to computer systems is illegal.

## How it Works

1. Loads passwords from `wordlist.txt`
2. Creates a queue with all passwords
3. Spawns multiple worker threads
4. Each thread attempts FTP login with a password
5. Stops all threads when valid credentials are found
6. Displays results with colored output

## Error Handling

- Handles `ftplib.error_perm` exceptions for invalid credentials
- Catches `FileNotFoundError` for missing wordlist
- Uses timeout to prevent hanging connections
- Properly closes threads when credentials are found

## Thread Safety

The tool uses Python's `queue.Queue()` which is thread-safe, and implements proper cleanup when credentials are found by clearing the queue and notifying all worker threads.