# Getting Started with Your SQL Database

This guide walks you through starting a PostgreSQL database that is already loaded
with sample data (the Northwind dataset). You will use **PGAdmin**, a graphical
tool that lets you write and run SQL queries in your browser.

Everything runs inside Docker containers, so you do not need to install PostgreSQL
or PGAdmin directly on your machine.

---

## Prerequisites

You should already have **WSL with Ubuntu** and the **WSL extension for VS Code**
installed. If you do not, check with your instructor.

### Install Docker Engine inside Ubuntu

Open a terminal in VS Code (make sure it says **Ubuntu** or **WSL** in the
dropdown — not PowerShell) and run these commands one at a time:

```bash
# Update package lists
sudo apt update

# Install dependencies
sudo apt install -y ca-certificates curl gnupg

# Add Docker's official GPG key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add Docker's repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine and the Compose plugin
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Let your user run Docker without sudo
sudo usermod -aG docker $USER
```

After running that last command, **close your terminal and open a new one** so the
group change takes effect.

Verify Docker is working:

```bash
docker --version
```

You should see something like `Docker version 27.x.x`. If you get a "permission
denied" error, make sure you opened a **new** terminal after the `usermod` step.

---

## Starting the Database

1. Open **VS Code** and connect to WSL (you should see `WSL: Ubuntu` in the
   bottom-left corner of the window).

2. Open a terminal (**Terminal > New Terminal** or `` Ctrl+` ``).

3. Navigate to this project folder:

   ```bash
   cd path/to/week3_sql_setup
   ```

4. Start everything:

   ```bash
   docker compose up -d
   ```

   The first time you run this, Docker will download the PostgreSQL and PGAdmin
   images. This may take a minute or two. After that, subsequent starts are fast.

   You should see output ending with something like:

   ```
   ✔ Container week3_sql_setup-db-1      Started
   ✔ Container week3_sql_setup-pgadmin-1 Started
   ```

---

## Opening PGAdmin

1. Open your **Windows browser** (Chrome, Edge, etc.).

2. Go to: **http://localhost:5050**

3. You will be taken straight into PGAdmin (no login required).

---

## Connecting to the Database

The Northwind database server is already registered for you in PGAdmin.

1. In the left sidebar, expand **Servers > Northwind**.
2. It will ask for a password. Type: **postgres** and click OK.
   - You can check "Save Password" so it does not ask again.
3. Expand **Databases > northwind > Schemas > public > Tables**.
4. You should see tables like `customers`, `orders`, `products`, and more.

---

## Running Your First Query

1. Click on the **northwind** database in the sidebar to select it.
2. Click the **Query Tool** button in the toolbar (it looks like a lightning bolt
   on a page), or go to **Tools > Query Tool**.
3. In the query editor, type:

   ```sql
   SELECT * FROM customers LIMIT 10;
   ```

4. Click the **Execute** button (the play/triangle icon) or press **F5**.
5. You should see 10 rows of customer data in the results panel below.

Try another one:

```sql
SELECT product_name, unit_price
FROM products
ORDER BY unit_price DESC
LIMIT 5;
```

This shows the 5 most expensive products in the database.

---

## Stopping the Database

When you are done working, run:

```bash
docker compose down
```

**Your data is saved.** The next time you run `docker compose up -d`, everything
will be exactly how you left it — any tables you created, rows you inserted, or
changes you made will still be there.

---

## Fully Resetting the Database

If you want to start completely fresh (wipe everything and re-load the original
Northwind data), run:

```bash
docker compose down -v
docker compose up -d
```

The `-v` flag deletes the saved data. When the containers start up again, the
database is re-created from scratch with the original Northwind tables and data.

---

## Quick Reference

| What you want to do            | Command                    |
| ------------------------------- | -------------------------- |
| Start the database              | `docker compose up -d`     |
| Stop the database (keep data)   | `docker compose down`      |
| Reset everything                | `docker compose down -v`   |
| Check if containers are running | `docker ps`                |
| View container logs             | `docker compose logs`      |
| Open PGAdmin                    | http://localhost:5050       |

---

## Troubleshooting

**"Cannot connect to the Docker daemon"**
The Docker service is not running. Start it:

```bash
sudo service docker start
```

**"Permission denied" when running docker commands**
Your user is not in the `docker` group. Run:

```bash
sudo usermod -aG docker $USER
```

Then close and reopen your terminal.

**Port 5050 is already in use**
Something else is using that port. Find out what:

```bash
sudo lsof -i :5050
```

Either stop that process or change the port in `docker-compose.yml` (change
`"5050:80"` to something else like `"5051:80"`, then use `http://localhost:5051`).

**PGAdmin is slow to load the first time**
This is normal. Give it 15-30 seconds on the first launch.

**The tables are missing / database is empty**
The Northwind data only loads the very first time the database starts (when there
is no existing data). If the tables are missing, do a full reset:

```bash
docker compose down -v
docker compose up -d
```
