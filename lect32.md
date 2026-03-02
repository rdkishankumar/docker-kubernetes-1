# Notes: Interactive Containers & Non-Web Applications

## Core Concept: Docker Is Not Just for Web Servers

While web development and running web servers is Docker's **most common use case**, Docker can be used for **any type of application**:

- Web servers (Node.js, Spring Boot, PHP, Python Flask)
- Utility scripts and CLI tools
- Data processing applications
- Machine learning pipelines
- One-off tasks that run and exit
- Interactive applications that need user input

---

## Example: Dockerizing a Python Utility Application

### The Application (`rng.py`)

A simple Python 3 script that:
1. Asks the user for a **min** number
2. Asks the user for a **max** number
3. Validates that min < max
4. Generates and outputs a **random number** in that range
5. **Exits** when done (not a long-running process)

### The Dockerfile

```dockerfile
FROM python                  # Python base image (from Docker Hub)
WORKDIR /app                 # Set working directory
COPY . /app                  # Copy Python source file(s) into the image
CMD ["python", "rng.py"]     # Run the Python script when container starts
```

**Key differences from the Node.js web app:**
- No `EXPOSE` — this is not a network-based application
- No `RUN npm install` equivalent — no dependencies to install
- The `CMD` runs a script that needs user input and eventually exits

---

## The Problem: Attached ≠ Interactive

### Attempt 1: Basic `docker run`

```bash
docker build .
docker run <image_id>
```

**Result: ERROR!**

The application crashes because:
- `docker run` starts in **attached mode** by default (you can see output)
- But attached mode only means **listening** to output
- You **cannot input** anything into the container by default
- The Python script expects user input and fails when it doesn't get it

> **Attached mode = listen to output only. It does NOT enable input.**

---

## The Solution: Interactive Mode with `-it`

### The Two Flags

| Flag | Long Form | Purpose |
|------|-----------|---------|
| `-i` | `--interactive` | Keeps **STDIN open** — allows you to send input to the container |
| `-t` | `--tty` | Allocates a **pseudo-TTY** (terminal) — provides the terminal device for input/output |

These are almost always used **together**:

```bash
docker run -it <image_id>
```

### How It Works

```
Your Terminal ←→ Pseudo-TTY (-t) ←→ Container STDIN (-i) ←→ Python script
   (you type)     (terminal device)    (input stream)        (receives input)
```

### Successful Run

```bash
docker run -it <image_id>
# Please enter the min number: 10
# Please enter the max number: 50
# Your random number is: 37
# (container exits — script is done)
```

The container shuts down automatically because the Python script finishes execution.

---

## Restarting Interactive Containers

### The Problem with `docker start`

```bash
docker start <container_name>
```

- Starts in **detached mode** by default
- No way to see output or provide input
- Useless for interactive applications

### Partial Fix: Attached Only

```bash
docker start -a <container_name>
```

- You can **see output** but behavior is strange
- You still can't properly **input** data

### Full Fix: Attached + Interactive

```bash
docker start -a -i <container_name>
```

or combined:

```bash
docker start -ai <container_name>
```

| Flag | Purpose |
|------|---------|
| `-a` | Attach to output (listen) |
| `-i` | Attach to input (interactive) |

> **Note:** You don't need `-t` again when restarting because the TTY allocation from the original `docker run -it` is **remembered** by the container.

---

## Complete Workflow

```bash
# 1. Build the image
docker build .

# 2. First run — must use -it for interactive apps
docker run -it <image_id>
# Enter input, get output, container exits

# 3. Check stopped containers
docker ps -a

# 4. Restart with input capability
docker start -ai <container_name>
# Enter input, get output, container exits again
```

---

## Comparison: Web Server vs Utility App

| Aspect | Web Server (Node.js/Spring Boot) | Utility App (Python script) |
|--------|----------------------------------|----------------------------|
| **Runs continuously** | Yes (long-running process) | No (runs and exits) |
| **Needs port publishing** | Yes (`-p 3000:80`) | No |
| **Needs EXPOSE** | Yes (documentation) | No |
| **Needs interactive mode** | Usually no | Yes (if user input required) |
| **Typical run command** | `docker run -d -p 3000:80 <img>` | `docker run -it <img>` |
| **Typical restart** | `docker start <name>` | `docker start -ai <name>` |
| **Detached mode useful** | Yes (runs in background) | No (need to interact) |

---

## Attached vs Detached vs Interactive Summary

```
docker run <image>           → Attached (listen only, no input)
docker run -d <image>        → Detached (background, no output, no input)
docker run -it <image>       → Attached + Interactive (listen + input)

docker start <container>     → Detached (default)
docker start -a <container>  → Attached (listen only)
docker start -ai <container> → Attached + Interactive (listen + input)
```

### Visual

```
┌──────────────────────────────────────────────────┐
│                  CONTAINER                        │
│                                                  │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐   │
│  │  STDOUT  │    │  STDIN   │    │   TTY    │   │
│  │ (output) │    │ (input)  │    │(terminal)│   │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘   │
│       │               │               │          │
└───────┼───────────────┼───────────────┼──────────┘
        │               │               │
   Attached (-a)   Interactive (-i)   TTY (-t)
   or default         flag             flag
   with run
```

---

# Spring Boot Equivalent

## Interactive Spring Boot Applications

While most Spring Boot apps are web servers, you can also build **CLI/utility applications** with Spring Boot:

### Spring Boot CLI Application Example

```java
@SpringBootApplication
public class MyCliApp implements CommandLineRunner {

    @Override
    public void run(String... args) throws Exception {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter min number: ");
        int min = scanner.nextInt();
        System.out.print("Enter max number: ");
        int max = scanner.nextInt();

        if (min >= max) {
            System.out.println("Error: min must be less than max");
            return;
        }

        int random = new Random().nextInt(max - min + 1) + min;
        System.out.println("Random number: " + random);
    }
}
```

### Dockerfile for CLI App

```dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/mycliapp-0.0.1-SNAPSHOT.jar app.jar
CMD ["java", "-jar", "app.jar"]
```

**Note:** No `EXPOSE` needed — it's not a web application.

### Running the Interactive Spring Boot CLI App

```bash
# Build
mvn clean package -DskipTests
docker build -t mycliapp:1.0 .

# Run interactively (MUST use -it)
docker run -it mycliapp:1.0
# Enter min number: 10
# Enter max number: 50
# Random number: 37

# Restart interactively
docker start -ai <container_name>
```

### Web Server vs CLI: Run Commands

```bash
# Spring Boot Web App (typical)
docker run -d -p 8080:8080 mywebapp:1.0

# Spring Boot CLI App (interactive)
docker run -it mycliapp:1.0

# Spring Boot Batch Job (runs and exits)
docker run mybatchjob:1.0
```

---

## Key Takeaways

1. **Docker works for any application type** — web servers, CLI tools, batch jobs, utilities
2. **Attached mode ≠ Interactive mode** — attached only lets you listen; interactive lets you input
3. **`-it` flags are essential** for applications that need user input
4. **`-i`** keeps STDIN open (input channel)
5. **`-t`** allocates a pseudo-terminal (the device for input/output)
6. **When restarting** interactive containers, use `docker start -ai`
7. **Not every app needs ports** — only network-based applications need `-p` and `EXPOSE`
8. **`docker run --help`** reveals all available configuration options