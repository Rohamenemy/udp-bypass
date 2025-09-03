UDP Packet Sender 🟢⚡

UDP Packet Sender is a lightweight and fast tool for sending UDP packets to a specific server or port. It supports custom payloads and provides real-time colored monitoring of sent packets and data volume. 📊

💡 Features:

Supports predefined payload types: cs16, fivem, gmod, csgo, ts3, amongus, source, discord1, discord2

Real-time display of packets per second and data transfer speed with colored output

Configurable number of threads and PPS (Packets Per Second) limit

Duration-based execution (in seconds)

⚠️ Important Note:
This tool is designed for legal testing and private/test networks only. Using it to attack external servers is illegal and the user is fully responsible for such actions.

📌 How to run from CMD:
```
python udp_sender.py <target_ip> <target_port> <threads> <maxpps> <duration> <packet_type>
```

Example:
```
python udp_sender.py 127.0.0.1 30120 10 -1 15 fivem
```
✅ This command sends fivem packets to IP 127.0.0.1 on port 30120 with 10 threads, unlimited PPS, for 15 seconds.
