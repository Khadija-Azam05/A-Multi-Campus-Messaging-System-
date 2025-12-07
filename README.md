**NU Information Exchange System – Multi-Campus Network System**

The NU Information Exchange System is a communication platform designed for FAST-NUCES campuses. It connects Lahore, Karachi, Peshawar, CFD, Multan, and Islamabad using a hybrid TCP + UDP architecture that enables real-time, reliable, and broadcast-based messaging across departments like Admissions, Academics, IT, and Sports.

**System Overview**

The Central Server (Islamabad) acts as the main hub, handling authentication, message routing, and admin controls. It maintains TCP connections with all campus clients while also receiving UDP heartbeat signals every ten seconds to track their online status. Each Campus Client sends messages through a persistent TCP connection and receives university-wide announcements sent via UDP broadcasts. An integrated Admin Console allows monitoring of connected campuses, viewing last-seen timestamps, and generating announcements.

**Communication Model**

The system uses TCP for all important one-to-one communication, ensuring reliable delivery of authenticated messages. In contrast, UDP handles lightweight tasks such as heartbeat updates and global announcements. Each connected campus runs in its own thread, while the server uses separate threads for client handling, heartbeat listening, and admin operations, enabling smooth and non-blocking communication.

**Message Handling and Monitoring**

Messages follow the format TargetCampus,TargetDept,Message, allowing the server to identify the correct destination. If a specific department is offline, the server forwards the message to any active client within that campus. All client applications maintain a local message history for review. Meanwhile, heartbeat messages in the format Campus|Department allow the admin to track the real-time availability of every campus.
