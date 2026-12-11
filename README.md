
# 🖥️ Ranjeet's System Monitor

### Real-Time Linux System Monitoring Tool Using C++17

**Developed by Ranjeet Kumar**

## 📌 About the Project

Ranjeet's System Monitor is a lightweight, console-based application developed using C++17 and Linux system programming. It monitors essential system resources in real time, including CPU utilization, memory consumption, system uptime, and running processes.

The application uses the Linux `/proc` filesystem to retrieve system-level information and displays it through a continuously refreshing terminal interface, providing functionality similar to the Linux `top` command.

## ✨ Features

- **CPU Monitoring:** Real-time CPU utilization tracking.
- **Memory Monitoring:** Displays RAM usage and memory statistics.
- **System Uptime:** Tracks total system running time.
- **Process Monitoring:** Displays running processes with PID, USER, CPU%, MEM%, RSS, and CMD.
- **Automatic Refresh:** Continuously updates system information.
- **Lightweight:** Efficient terminal-based implementation.
- **Linux Integration:** Retrieves system information through the `/proc` filesystem.

## 🛠️ Technologies Used

- C++17
- Linux System Programming
- Linux `/proc` Filesystem
- GCC/G++ Compiler

## 📂 Project Structure

```text
Ranjeet-System-Monitor/
│
├── include/
│   ├── process.h
│   └── system_monitor.h
│
├── bin/
│   └── system_monitor
│
├── src/
│   ├── main.cpp
│   └── system_monitor.cpp
│
└── README.md
```

## ⚙️ Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/ranjeet-1812/Ranjeet-System-Monitor.git
```

### 2. Navigate to the Project Directory

```bash
cd Ranjeet-System-Monitor
```

### 3. Compile the Project

```bash
g++ -std=c++17 -Iinclude src/main.cpp src/system_monitor.cpp -o bin/system_monitor
```

### 4. Run the Application

```bash
./bin/system_monitor
```

## 📊 System Information Monitored

| Parameter | Description |
|---|---|
| CPU Usage | Overall processor utilization |
| Memory Usage | RAM consumption and availability |
| System Uptime | Total system running duration |
| PID | Process identification number |
| USER | Process owner |
| CPU% | CPU consumption by process |
| MEM% | Memory consumption by process |
| RSS | Resident memory size |
| CMD | Process command name |

## 🎯 Learning Outcomes

- Understanding C++17 programming.
- Exploring Linux system programming.
- Working with the Linux `/proc` filesystem.
- Understanding CPU and memory utilization.
- Learning process monitoring and system resource management.
- Organizing C++ projects using header and source files.

## 🔮 Future Enhancements

- CPU core-wise monitoring.
- Disk usage monitoring.
- Network activity monitoring.
- Process search and filtering.
- Performance alerts.
- Historical resource usage statistics.

## 👨‍💻 Developer

**Ranjeet Kumar**

B.Tech – Computer Science and Engineering

**Project:** Ranjeet's System Monitor

**GitHub:** [ranjeet-1812](https://github.com/ranjeet-1812)

---

⭐ If you find this project useful, consider giving it a star!

*Built with C++17 to explore Linux internals and real-time system performance monitoring.*
