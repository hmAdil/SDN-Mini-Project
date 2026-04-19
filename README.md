# Port Status Monitoring Tool

## Problem Statement
In traditional networks, monitoring port activity and status is difficult due to lack of centralized control. This project uses Software Defined Networking (SDN) to monitor switch port status and network traffic dynamically using a controller.

---

## Objective
- Monitor packet activity across switch ports
- Detect port status changes (UP/DOWN)
- Log traffic details (protocol, IP, ports)
- Demonstrate controller-based network visibility

---

## Tech Stack
- Mininet (Network Emulator)
- Open vSwitch
- Ryu Controller (Python)
- OpenFlow 1.3
- Python 3

---

## Project Structure
- `port_status_monitor.py` → Ryu controller (core logic)
- `topo.py` → Custom Mininet topology

---

## Setup
Install dependencies on Ubuntu:

```bash
sudo apt update
sudo apt install mininet openvswitch-switch iperf -y
pip3 install ryu
```

---

## Execution Steps

### Step 1: Start Controller
```bash
ryu-manager port_status_monitor.py
```

### Step 2: Run Topology
```bash
sudo python3 topo.py
```

---

## Demo Commands (Inside Mininet)

```bash
pingall
h1 iperf -s &
h2 iperf -c h1
link h2 s1 down
link h2 s1 up
```

---

## SDN Logic

The controller implements a learning switch behavior using OpenFlow:

- Handles `packet_in` events from the switch
- Extracts packet details (IP, protocol, ports)
- Learns MAC-to-port mapping
- Installs flow rules to avoid repeated controller involvement

### Flow Rule (Match–Action)
- Match: source MAC, destination MAC, input port
- Action: forward to correct output port

This reduces controller overhead and improves performance.

---

## Performance Evaluation

- Ping is used to measure latency between hosts
- Iperf is used to measure throughput
- Flow rules reduce repeated packet_in events, improving efficiency

**Observation:**
After initial packets, traffic flows directly via switch due to installed flow rules.

---

## Expected Output

- Controller logs packet-in events
- Logs showing protocol, IP, and port usage
- Logs for port UP/DOWN changes
- Ping shows connectivity
- Iperf shows throughput

---

## Sample Output

```text
[PACKET] dpid=1 | TCP | 10.0.0.1:1234 -> 10.0.0.2:80
PORT STATUS | dpid=1 | port=2 | state=DOWN
PORT STATUS | dpid=1 | port=2 | state=UP
```

---

## Conclusion
This project demonstrates how SDN enables centralized monitoring of network behavior. Using Ryu and Mininet, real-time port status tracking and packet inspection are implemented, showcasing flexibility and visibility provided by SDN architecture.

---

## Cleanup

```bash
sudo mn -c
```