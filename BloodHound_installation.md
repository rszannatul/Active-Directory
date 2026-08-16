The fastest way to install **BloodHound Community Edition (CE)** is using SpecterOps' official `bloodhound-cli` or `docker compose`.

Before starting, ensure **Docker** and **Docker Compose** are installed and the Docker daemon is running.

---

### Option 1: Using `bloodhound-cli` (Recommended)

1. **Download the BloodHound CLI Binary:** Select the snippet matching your operating system.
**Linux (amd64):**

```bash
wget https://github.com/SpecterOps/bloodhound-cli/releases/latest/download/bloodhound-cli-linux-amd64.tar.gz
tar -xvzf bloodhound-cli-linux-amd64.tar.gz

```

**macOS (ARM/Apple Silicon):**

bash
```
curl -L -o bloodhound-cli-darwin-arm64.tar.gz https://github.com/SpecterOps/bloodhound-cli/releases/latest/download/bloodhound-cli-darwin-arm64.tar.gz
```
```
tar -xvzf bloodhound-cli-darwin-arm64.tar.gz

```

**Windows (PowerShell):**

powershell
```
curl.exe -L -o "$env:USERPROFILE\Downloads\bloodhound-cli-windows-amd64.zip" https://github.com/SpecterOps/bloodhound-cli/releases/latest/download/bloodhound-cli-windows-amd64.zip
cd "$env:USERPROFILE\Downloads"
```
```
tar -xf bloodhound-cli-windows-amd64.zip

```


2. **Run the Install Command:** Allocates containers and initializes graph databases.
Run the binary executable from your terminal:

bash
# Linux / macOS
```
./bloodhound-cli install
```
# Windows PowerShell
```
.\bloodhound-cli install

```


3. **Capture the Initial Credentials:** Do not close the terminal immediately.
Wait for the setup to finish. The terminal will print a **randomly generated admin password**:

text
[+] BloodHound is ready to go!
[+] You can log in as `admin` with this password: <GENERATED_PASSWORD>




4. **Access the Web Interface:**
Navigate to `http://localhost:8080/ui/login` in your web browser. Log in with:

* **Username:** `admin` (or `admin@example.com`)
* **Password:** *(the generated string from Step 3)*

You will be prompted to set a new password upon your initial login.


---

### Option 2: Direct Docker Compose One-Liner

If you prefer not to download the CLI utility and already have Docker running, spin up the stack directly:

```bash
curl -L https://ghst.ly/getbhce | docker compose -f - up -d

```

Watch the container logs (`docker compose logs -f`) during the first boot to retrieve your generated initial `admin` password.

username : admin
password: 
```
FSRKIXyspcXtW8O0mSj3SmywDS2i4ial
```
