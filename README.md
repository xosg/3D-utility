# 3D-utility

This repository is a collection of Unreal Engine 5 (UE5) plugins, tools, and demo projects for 3D visualization, cloud rendering, and utility development. It includes ready-to-use plugins, demo projects, and lightweight web tools for rapid development and deployment.

## Repository Structure

| Folder/Project                | Description |
|-------------------------------|-------------|
| **demo-main**                 | 3D visualization demo project for UE5, includes packaged app and setup instructions. |
| **heatmap-main**              | UE5 project for heatmap visualization. |
| **InConfig-main**             | Plugin for easy config file read/write in UE5 (supports editor/runtime). |
| **InHttpClient-main**         | Blueprint HTTP client plugin for UE5, simple HTTP requests with baseurl support. |
| **InJson-main**               | Blueprint JSON plugin for UE5, convert between JSON strings and structs. |
| **InVideo-main**              | UE5 plugin for RTSP video playback and runtime MP4 output. |
| **InWebSocketClient-main**    | Blueprint WebSocket client for UE5, easy real-time communication. |
| **MagicDecal-main**           | UE5 plugin for advanced decal rendering. |
| **model-view-main**           | Lightweight 3D model viewer (web, zero-dependency, custom format). |
| **peer-stream-main**          | Lightweight Pixel Streaming SDK for UE5, includes signaling server and browser SDK. |
| **PeerStreamEnterprise-main** | Enterprise-level cloud rendering management platform for UE instances. |
| **SingleTon-main**            | UE5 plugin for single-instance app launch (with multi-instance support via ID). |

## Getting Started

Most plugins and projects are ready to use or build. For details, see the README in each subfolder. Example for demo-main:

```sh
# Clone with submodules
git clone https://github.com/inveta/demo.git --recurse-submodules

# Add/update submodules (if needed)
git submodule add https://github.com/inveta/PLSB Plugins
git submodule add https://github.com/inveta/SingleTon Plugins
git submodule add https://github.com/inveta/peer-stream
git submodule update --remote
```

## Requirements

- Windows 10 or later
- NodeJS 16+
- Dedicated GPU (NVIDIA/AMD, not too old)
- Chrome, Edge, or Firefox browser
- For UE5 projects: Install DirectX if prompted (UEPrereqSetup_x64.exe)

## License

See each subproject for license details. Most plugins are MIT or similar.

---
For more information, see the README in each subfolder or visit the [inveta GitHub](https://github.com/inveta).