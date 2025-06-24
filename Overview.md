# 📦 FlexComm Overview

FlexComm is a modular, protocol-agnostic communication framework for Unity, designed to simplify and unify integration with external systems such as robots, IoT devices, simulations, and digital twins. Whether you're building XR interfaces, industrial simulations, or AI-driven agents, FlexComm enables consistent, flexible, and robust communication across platforms.

## ✨ Key Features

✅ Protocol-Agnostic Design: Send and receive data without worrying about the underlying transport. Switch protocols at runtime with no code changes to your logic.

✅ Unified Message Structure: FlexComm uses a central FlexMessage format to handle text, JSON, binary, and file data in a consistent and extensible way.

✅ Cross-Platform Support: Works across Windows, UWP, WebGL, Android, and iOS (with limitations). Each protocol is implemented with platform compatibility in mind.

✅ Built-In Protocol Support: Includes out-of-the-box support for:

MQTT

TCP / UDP

REST (HTTP)

WebSocket

Serial / COM

🔜 WebRTC (planned)

✅ Dynamic Routing & Filtering: FlexClient handles message routing internally, using the target field or metadata for client-specific logic and filtering.

✅ Streaming & File Transfer: Stream webcam feeds, RenderTextures, or files over supported protocols using handlers like StreamHandler and FlexFileTransferHandler.

✅ Modular & Extensible: Add your own protocols, handlers, and routing logic. FlexComm is designed to scale with your architecture.

## 🧠 Academic Roots

FlexComm is the spiritual successor to DTStacks, a research-grade MQTT framework presented at APMS 2024.

📄 DOI: 10.1016/j.procir.2024.10.165

It has since grown to support a wider range of protocols and use cases across XR, robotics, and smart manufacturing.## # ### 


## 🔗 Where to Get FlexComm

FlexComm is available on the Unity Asset Store:🌐 [www.eagle-creative.com/flexcomm](https://www.eagle-creative.com/flexcomm)

For enterprise or academic licensing inquiries, please contact:✉️ info@eagle-creative.com

## 🧪 Related: FlexComm-Lab

For standalone testing tools, mock servers, and experimental modules, visit the companion repository:🔬 [FlexComm-Lab on GitHub](https://github.com/Eagle-Creative/FlexComm-Lab)

FlexComm-Lab includes:

Server scripts for remote TCP, UDP, REST, WebSocket, Serial servers
ROS tools
Experimental functionality which are not part of the official Asset Store Package in Unity.
