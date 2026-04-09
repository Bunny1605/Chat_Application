# Chat_Application🖥️ Python Chat Application
📌 Overview
This repository contains a basic text-based chat application built in Python using a client-server model. It allows multiple users to connect to a server and exchange messages in real-time via the command line. The project demonstrates the fundamentals of socket programming and multithreading in Python.

⚙️ Features
🧩 Client-Server Architecture: Server handles multiple clients simultaneously.

💬 Real-Time Messaging: Messages sent by one client are broadcast to all others.

🔄 Multithreading: Each client runs on a separate thread for smooth communication.

🖥️ Command-Line Interface: Lightweight and easy to run without external dependencies.

🛠️ Requirements
Python 3.x

No external libraries required (uses built-in socket and threading modules).

🚀 Getting Started
1. Clone the Repository
bash
git clone https://github.com/your-username/chat-app.git
cd chat-app
2. Start the Server
Run the server script:

bash
python server.py
The server will start listening on 127.0.0.1:5555.

3. Start Clients
Open two (or more) terminals and run:

bash
python client.py
Each client will connect to the server and can start sending messages.

📂 Project Structure
Code
chat-app/
│── server.py   # Server code
│── client.py   # Client code
│── README.md   # Documentation
🖊️ Example Usage
Server Output:

Code
[SERVER STARTED] Waiting for connections...
[NEW CONNECTION] ('127.0.0.1', 50512) connected.
[NEW CONNECTION] ('127.0.0.1', 50513) connected.
Client 1:

Code
Hello from Client 1
Client 2:

Code
Hello from Client 2
Both clients will see each other’s messages in real-time.

🔮 Future Improvements
Add usernames for better identification.

Include timestamps for messages.

Implement encryption for secure communication.

Support chat rooms or private messaging.

🤝 Contributing
Contributions are welcome!

Fork the repository

Create a new branch (feature-xyz)

Commit your changes

Push to your branch

Open a Pull Request

📜 License
This project is licensed under the MIT License. You are free to use, modify, and distribute it for educational and personal purposes.
