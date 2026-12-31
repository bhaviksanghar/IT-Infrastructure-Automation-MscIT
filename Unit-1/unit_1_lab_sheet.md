# Unit 1 Lab Sheet (Practicals 1.1 and 1.2)

Type the commands yourself. Read each error message before asking for help.

## Warm-up: basic commands

| Command | Use |
| :--- | :--- |
| `pwd` | Show current folder |
| `ls -la` | List all files |
| `cd folder`, `cd ..` | Go into a folder, go back |
| `mkdir name` | Make a folder |
| `nano file` | Edit a file (`Ctrl+O` save, `Ctrl+X` exit) |
| `cat file` | Show a file |
| `sudo command` | Run as administrator |

## Practical 1.1: Manual web server setup and config files

Write down your start time and every step you do.

1. Install and start the web server:
   ```bash
   sudo apt update
   sudo apt install nginx python3-yaml
   sudo systemctl start nginx
   ```
2. Make your page, then open `http://localhost`:
   ```bash
   echo "<h1>My College Server</h1>" | sudo tee /var/www/html/index.html
   ```
3. Make a folder: `mkdir -p ~/prac1 && cd ~/prac1`
4. Create `server.yaml`:
   ```yaml
   package: nginx
   port: 80
   page_title: My College Server
   ```
5. Create `server.json`:
   ```json
   {
     "package": "nginx",
     "port": 80,
     "page_title": "My College Server"
   }
   ```
6. Create `read_config.py` and run it with `python3 read_config.py`:
   ```python
   import json
   import yaml

   with open("server.yaml") as f:
       print("From YAML:", yaml.safe_load(f))

   with open("server.json") as f:
       print("From JSON:", json.load(f))
   ```
7. Remove the web server:
   ```bash
   sudo apt purge nginx nginx-common
   sudo apt autoremove
   sudo rm -f /var/www/html/index.html
   ```

**Submit:** your steps, time taken, the three files and the program output.

## Practical 1.2: Idempotency and drift

Make a folder: `mkdir -p ~/prac2 && cd ~/prac2`

**A. Not idempotent.** Create `add.sh`, run `bash add.sh` three times, then `cat app.conf`.
```bash
#!/bin/bash
echo "port=8080" >> app.conf
```

**B. Idempotent.** Run `rm app.conf`, create `add_once.sh` and run it three times.
```bash
#!/bin/bash
grep -qxF "port=8080" app.conf 2>/dev/null || echo "port=8080" >> app.conf
```

**C. Drift.** Run `cp app.conf desired.conf`, then create `check.sh`.
```bash
#!/bin/bash
if diff desired.conf app.conf; then
    echo "No drift"
else
    echo "Drift detected!"
fi
```
Run `bash check.sh`. Change the port in `app.conf` by hand and run it again.

**Answer:**
1. What is the difference between `>` and `>>`?
2. After changing the port to 9090, run `add_once.sh`. What happens, and why?

**Submit:** the three scripts, their output and your answers.
