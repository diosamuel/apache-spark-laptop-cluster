# Apache Spark 4.3.0 --- Two-Node Standalone Cluster Setup

This guide summarizes the setup for connecting two laptops into one
Spark Standalone cluster.

## 1. Cluster architecture

### Laptop A --- Spark Master

-   OS: Windows 10
-   Spark: 4.3.0
-   Java: 17
-   LAN IP: `192.168.1.8`
-   Master RPC: `7077`
-   Master Web UI: `8080`

### Laptop B --- Spark Worker

-   OS: Linux Mint XFCE
-   Spark: 4.3.0
-   Java: 21
-   LAN IP: `192.168.1.14`
-   Worker RPC: `7078`
-   Worker Web UI: `8081`
-   Allocated resources: 2 CPU cores, 4 GB RAM

**Important:** Spark Master runs directly on Windows. No WSL2 and no
`netsh portproxy` are required; Laptop B connects straight to Laptop A's
LAN IP.

## 2. Prerequisites

Both laptops should: - Be connected to the same Wi-Fi/LAN. - Have Spark
4.3.0 installed. - Have a compatible Java version. - Be able to
communicate over the required network ports.

On Laptop A, install a JDK 17 (for example Eclipse Temurin 17) and unpack
the Spark 4.3.0 binary distribution (for example to
`C:\spark\spark-4.3.0-bin-hadoop3`).

Check Spark and Java on both machines:

``` bash
java -version
spark-submit --version
```

On Windows the same commands work from `cmd` or PowerShell once the Spark
`bin` directory is on `PATH`.

## 3. Configure Laptop A --- Spark Master

### Step 1: Set environment variables

Open a Command Prompt (or set these permanently with `setx`):

``` bat
set JAVA_HOME=C:\Program Files\Java\jdk-17
set SPARK_HOME=C:\spark\spark-4.3.0-bin-hadoop3
set PATH=%PATH%;%SPARK_HOME%\bin;%SPARK_HOME%\sbin
```

To persist them across sessions:

``` bat
setx JAVA_HOME "C:\Program Files\Java\jdk-17"
setx SPARK_HOME "C:\spark\spark-4.3.0-bin-hadoop3"
setx PATH "%PATH%;%SPARK_HOME%\bin;%SPARK_HOME%\sbin"
```

Open a new terminal after using `setx` so the values take effect.

### Step 2: Get the current LAN IP

``` bat
ipconfig
```

Example output:

``` text
IPv4 Address. . . . . . . . . . . : 192.168.1.8
```

Use this LAN address, not a WSL or Hyper-V virtual adapter address.

### Step 3: Configure Spark Master

Create or edit:

``` bat
notepad %SPARK_HOME%\conf\spark-env.cmd
```

Example configuration:

``` bat
set SPARK_MASTER_HOST=192.168.1.8
set SPARK_MASTER_PORT=7077
set SPARK_MASTER_WEBUI_PORT=8080
```

Save the file.

### Step 4: Start Spark Master

``` bat
start-master.cmd
```

Check the process:

``` bat
jps
```

Expected:

``` text
Master
Jps
```

Open the Master UI on Laptop A:

``` text
http://localhost:8080
```

## 4. Allow inbound traffic on Windows Firewall

Because Spark listens directly on Windows, allow inbound TCP traffic on
the Master ports so Laptop B can reach them.

### Step 1: Open PowerShell as Administrator

Check existing rules:

``` powershell
Get-NetFirewallRule -DisplayName "Spark Master" -ErrorAction SilentlyContinue
```

### Step 2: Add the rule (if it does not exist)

``` powershell
New-NetFirewallRule `
  -DisplayName "Spark Master" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 7077,8080 `
  -Action Allow
```

### Step 3: Verify the rule

``` powershell
Get-NetFirewallRule -DisplayName "Spark Master"
```

No port forwarding is needed, so there is no IP to keep in sync when the
machine reboots.

## 5. Configure Laptop B --- Spark Worker

### Step 1: Set environment variables

Inside Linux Mint:

``` bash
export SPARK_HOME=$HOME/apps/spark
export PATH=$PATH:$SPARK_HOME/bin:$SPARK_HOME/sbin

export SPARK_LOCAL_IP=$(hostname -I | awk '{print $1}')
export SPARK_LOG_DIR=$HOME/spark-logs
export SPARK_WORKER_DIR=$HOME/spark-work
```

Check the IP:

``` bash
echo $SPARK_LOCAL_IP
```

Expected:

``` text
192.168.1.14
```

### Step 2: Test connectivity to Laptop A

``` bash
nc -vz 192.168.1.8 7077
```

Expected:

``` text
Connection to 192.168.1.8 7077 port [tcp/*] succeeded!
```

This verifies TCP connectivity to the Master port. It does not by itself
prove that Spark RPC registration will succeed.

### Step 3: Start Spark Worker

``` bash
start-worker.sh \
  --host "$SPARK_LOCAL_IP" \
  --port 7078 \
  --webui-port 8081 \
  --cores 2 \
  --memory 4G \
  spark://192.168.1.8:7077
```

The Worker connects to the Master through Laptop A's LAN IP.

### Step 4: Check Worker logs

``` bash
tail -f ~/spark-logs/*Worker*.out
```

Look for a successful registration message, such as:

``` text
Successfully registered with master
```

## 6. Verify the cluster

Open the Spark Master UI on Laptop A:

``` text
http://localhost:8080
```

You should see: - 1 Worker - 2 CPU cores - 4 GB memory - Worker status:
ALIVE

You can also open the Worker UI directly on Laptop B:

``` text
http://localhost:8081
```

## 7. Useful commands

| Task                    | Command                                     |
| ----------------------- | ------------------------------------------- |
| Start Master (Windows)  | `start-master.cmd`                          |
| Stop Master (Windows)   | `stop-master.cmd`                           |
| Start Worker (Linux)    | `start-worker.sh ...`                       |
| Stop Worker (Linux)     | `stop-worker.sh`                            |
| Check Java processes    | `jps`                                       |
| Check Master logs       | `tail -f ~/spark-logs/*Master*.out`         |
| Check Worker logs       | `tail -f ~/spark-logs/*Worker*.out`         |
| Check listening ports   | `ss -lntp` (Linux) / `netstat -ano` (Win)   |
| Check firewall rule     | `Get-NetFirewallRule -DisplayName "Spark Master"` |

## 8. Important networking notes

1.  **Use `192.168.1.8:7077` from Linux Mint.** This is Laptop A's
    Windows LAN address.
2.  **Windows Firewall must allow inbound TCP `7077` and `8080`** from
    Laptop B. See section 4.
3.  **Use the real LAN adapter IP on Windows.** `ipconfig` may list
    virtual adapters (Hyper-V, VPN, WSL); pick the one on your
    Wi-Fi/LAN subnet.
4.  **Keep the Master and Worker running** while using the cluster.
5.  **Worker registration is not the same as distributed job
    execution.** Spark drivers and executors also need to communicate
    across the network. For actual distributed PySpark workloads,
    configure and test driver and Block Manager networking as a separate
    step.
6.  **Native Windows Spark may need Hadoop winutils.** Some Spark
    operations that touch the local/HDFS filesystem on Windows expect
    `winutils.exe` and `hadoop.dll`. If you hit `NativeIO` or
    `winutils` errors, set `HADOOP_HOME` to a matching Hadoop winutils
    directory and add its `bin` to `PATH`.

## 9. Cluster configuration summary

| Component          | Laptop A            | Laptop B   |
| ------------------ | ------------------- | ---------- |
| Operating system   | Windows 10          | Linux Mint |
| Spark version      | 4.3.0               | 4.3.0      |
| Java               | 17                  | 21         |
| Spark role         | Master              | Worker     |
| LAN IP             | `192.168.1.8`       | `192.168.1.14` |
| Spark RPC          | `7077`              | `7078`     |
| Web UI             | `8080`              | `8081`     |
| Allocated cores    | ---                 | 2          |
| Allocated memory   | ---                 | 4 GB       |

**Current result:** The two-machine Spark Standalone cluster has Laptop
A acting as Master and Laptop B registered as a Worker.

The next milestone is to submit a PySpark job and verify that Spark
actually executes tasks on Laptop B, rather than only running locally on
Laptop A.
