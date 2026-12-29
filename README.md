# Awesome AI Embedded [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Things you can build when AI meets microcontrollers, embedded Linux and circuit boards.

This list covers three things: devices with AI inside, tools that let AI work on real hardware, and firmware built with AI assistants such as Claude Code and ChatGPT.

## Contents

- [Start here](#start-here)
- [Build a voice assistant or AI companion](#build-a-voice-assistant-or-ai-companion)
- [Build a desk gadget for your coding agent](#build-a-desk-gadget-for-your-coding-agent)
- [Run an AI agent on the device](#run-an-ai-agent-on-the-device)
- [Run models on small hardware](#run-models-on-small-hardware)
- [Let AI flash, debug and test your board](#let-ai-flash-debug-and-test-your-board)
- [Teach your coding agent embedded development](#teach-your-coding-agent-embedded-development)
- [Design a circuit board with AI](#design-a-circuit-board-with-ai)
- [Embedded Linux and board bring-up](#embedded-linux-and-board-bring-up)
- [Robots and vehicles](#robots-and-vehicles)
- [Built with AI](#built-with-ai)
- [Related lists](#related-lists)
- [Contributing](#contributing)

## Start here

Six projects that show the range of what is possible.

- [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) ![stars](https://img.shields.io/github/stars/78/xiaozhi-esp32?style=flat&label=%E2%98%85) - Talk to an LLM through an ESP32: real-time voice and multimodal firmware with open protocols.
- [mimiclaw](https://github.com/memovai/mimiclaw) ![stars](https://img.shields.io/github/stars/memovai/mimiclaw?style=flat&label=%E2%98%85) - A personal AI agent that runs on a $5 chip, with no Linux underneath.
- [KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server) ![stars](https://img.shields.io/github/stars/mixelpixx/KiCAD-MCP-Server?style=flat&label=%E2%98%85) - Lets Claude and other LLMs work directly in KiCad on circuit boards.
- [Embedded-AI-Harness](https://github.com/SensorsIot/Embedded-AI-Harness) ![stars](https://img.shields.io/github/stars/SensorsIot/Embedded-AI-Harness?style=flat&label=%E2%98%85) - AI writes, flashes and tests firmware on real hardware in a closed loop.
- [picoclaw](https://github.com/sipeed/picoclaw) ![stars](https://img.shields.io/github/stars/sipeed/picoclaw?style=flat&label=%E2%98%85) - Tiny personal AI assistant designed to deploy on very small machines.
- [z80ai](https://github.com/HarryR/z80ai) ![stars](https://img.shields.io/github/stars/HarryR/z80ai?style=flat&label=%E2%98%85) - A 2-bit language model small enough for an 8-bit Z80.

## Build a voice assistant or AI companion

- [ElatoAI](https://github.com/akdeb/ElatoAI) ![stars](https://img.shields.io/github/stars/akdeb/ElatoAI?style=flat&label=%E2%98%85) - Real-time voice AI on ESP32 for toys, companions and devices, with 100+ models.
- [py-xiaozhi](https://github.com/huangjunsen0406/py-xiaozhi) ![stars](https://img.shields.io/github/stars/huangjunsen0406/py-xiaozhi?style=flat&label=%E2%98%85) - Python voice assistant client with MCP integrations and IoT support.
- [echokit_server](https://github.com/second-state/echokit_server) ![stars](https://img.shields.io/github/stars/second-state/echokit_server?style=flat&label=%E2%98%85) - Open source voice agent platform.
- [esp32-thinks](https://github.com/raullenchai/esp32-thinks) ![stars](https://img.shields.io/github/stars/raullenchai/esp32-thinks?style=flat&label=%E2%98%85) - Voice assistant with a wake word or knob that works with any OpenAI-compatible model.
- [esp_ai](https://github.com/iamankushpandit/esp_ai) ![stars](https://img.shields.io/github/stars/iamankushpandit/esp_ai?style=flat&label=%E2%98%85) - Fully offline speech-to-text, tiny LLM and speech output on an ESP32-S3.
- [be-more-agent](https://github.com/brenpoly/be-more-agent) ![stars](https://img.shields.io/github/stars/brenpoly/be-more-agent?style=flat&label=%E2%98%85) - Local AI agent running on a Raspberry Pi.
- [maxheadbox](https://github.com/syxanash/maxheadbox) ![stars](https://img.shields.io/github/stars/syxanash/maxheadbox?style=flat&label=%E2%98%85) - Tiny, local, voice-activated LLM agent on a Raspberry Pi.
- [gpt-home](https://github.com/judahpaul16/gpt-home) ![stars](https://img.shields.io/github/stars/judahpaul16/gpt-home?style=flat&label=%E2%98%85) - Raspberry Pi smart home assistant built with LiteLLM and LangGraph.
- [AI_StackChan_Ex](https://github.com/ronron-gh/AI_StackChan_Ex) ![stars](https://img.shields.io/github/stars/ronron-gh/AI_StackChan_Ex?style=flat&label=%E2%98%85) - Extended AI firmware for the Stack-chan desktop robot (Japanese docs).
- [talking-flower](https://github.com/manaporkun/talking-flower) ![stars](https://img.shields.io/github/stars/manaporkun/talking-flower?style=flat&label=%E2%98%85) - Turns a Nintendo Talking Flower toy into a voice assistant with a Raspberry Pi.

## Build a desk gadget for your coding agent

- [claude-desktop-buddy](https://github.com/anthropics/claude-desktop-buddy) ![stars](https://img.shields.io/github/stars/anthropics/claude-desktop-buddy?style=flat&label=%E2%98%85) - Reference and example for the Claude desktop Bluetooth API for makers.
- [Clawdmeter](https://github.com/HermannBjorgvin/Clawdmeter) ![stars](https://img.shields.io/github/stars/HermannBjorgvin/Clawdmeter?style=flat&label=%E2%98%85) - ESP32 display that shows your Claude Code usage.
- [claude-desktop-buddy-esp32](https://github.com/vthinkxie/claude-desktop-buddy-esp32) ![stars](https://img.shields.io/github/stars/vthinkxie/claude-desktop-buddy-esp32?style=flat&label=%E2%98%85) - Desktop Buddy for an ESP32-S3 touch AMOLED board.
- [vibepulse](https://github.com/niclasvestlund-YT/vibepulse) ![stars](https://img.shields.io/github/stars/niclasvestlund-YT/vibepulse?style=flat&label=%E2%98%85) - ESP32-S3 AMOLED showing Claude Code and Codex usage, with alerts you can answer.
- [m5-paper-buddy](https://github.com/op7418/m5-paper-buddy) ![stars](https://img.shields.io/github/stars/op7418/m5-paper-buddy?style=flat&label=%E2%98%85) - E-ink Claude Code companion with hardware approval buttons.
- [claude-buddy-pico](https://github.com/amargandhi/claude-buddy-pico) ![stars](https://img.shields.io/github/stars/amargandhi/claude-buddy-pico?style=flat&label=%E2%98%85) - Desktop Buddy port for the Raspberry Pi Pico 2 W with a 3D-printable case.
- [claupper](https://github.com/Wet-wr-Labs/claupper) ![stars](https://img.shields.io/github/stars/Wet-wr-Labs/claupper?style=flat&label=%E2%98%85) - One-handed remote for a coding agent, on a Flipper Zero.

## Run an AI agent on the device

- [esp-claw](https://github.com/espressif/esp-claw) ![stars](https://img.shields.io/github/stars/espressif/esp-claw?style=flat&label=%E2%98%85) - Espressif's "chat coding" AI agent framework for IoT devices.
- [zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) ![stars](https://img.shields.io/github/stars/zeroclaw-labs/zeroclaw?style=flat&label=%E2%98%85) - Small, fast AI assistant infrastructure for any OS and platform.
- [TuyaOpen](https://github.com/tuya/TuyaOpen) ![stars](https://img.shields.io/github/stars/tuya/TuyaOpen?style=flat&label=%E2%98%85) - AI and IoT framework for Tuya T-series chips, ESP32 and more.
- [edge-agents](https://github.com/ForestHubAI/edge-agents) ![stars](https://img.shields.io/github/stars/ForestHubAI/edge-agents?style=flat&label=%E2%98%85) - 30 MB agent runtime for Linux boards with GPIO, UART and MQTT nodes.
- [bubbaloop](https://github.com/kornia/bubbaloop) ![stars](https://img.shields.io/github/stars/kornia/bubbaloop?style=flat&label=%E2%98%85) - Single Rust binary that lets agents manage cameras, sensors and robots.
- [NeoMind](https://github.com/camthink-ai/NeoMind) ![stars](https://img.shields.io/github/stars/camthink-ai/NeoMind?style=flat&label=%E2%98%85) - Offline edge AI and IoT platform with an MQTT broker and local LLM agents.

## Run models on small hardware

For classic TinyML, see [related lists](#related-lists).

- [pocket-tank](https://github.com/mediacutlet/pocket-tank) ![stars](https://img.shields.io/github/stars/mediacutlet/pocket-tank?style=flat&label=%E2%98%85) - A 14M-parameter LLM keeps a virtual fish tank alive on an $8 ESP32-S3.
- [esp32-llm](https://github.com/DaveBben/esp32-llm) ![stars](https://img.shields.io/github/stars/DaveBben/esp32-llm?style=flat&label=%E2%98%85) - Runs a small LLM on an ESP32.
- [ESP32s3-LLM-Cluster](https://github.com/Low-Zi-Hong/ESP32s3-LLM-Cluster) ![stars](https://img.shields.io/github/stars/Low-Zi-Hong/ESP32s3-LLM-Cluster?style=flat&label=%E2%98%85) - Seven ESP32-S3 boards share a 0.4B ternary model over SPI.
- [needle-2-esp32](https://github.com/andrisgauracs/needle-2-esp32) ![stars](https://img.shields.io/github/stars/andrisgauracs/needle-2-esp32?style=flat&label=%E2%98%85) - 45M-parameter model that turns plain English into JSON tool calls, offline on an ESP32-S3.
- [OnnxStream](https://github.com/vitoplantamura/OnnxStream) ![stars](https://img.shields.io/github/stars/vitoplantamura/OnnxStream?style=flat&label=%E2%98%85) - Lightweight ONNX inference that can run Stable Diffusion XL on a Pi Zero 2.
- [emlearn](https://github.com/emlearn/emlearn) ![stars](https://img.shields.io/github/stars/emlearn/emlearn?style=flat&label=%E2%98%85) - Machine learning inference engine for microcontrollers.
- [rkllama](https://github.com/NotPunchnox/rkllama) ![stars](https://img.shields.io/github/stars/NotPunchnox/rkllama?style=flat&label=%E2%98%85) - Ollama alternative for Rockchip NPUs.
- [open_rknpu2_lm_infer](https://github.com/happyme531/open_rknpu2_lm_infer) ![stars](https://img.shields.io/github/stars/happyme531/open_rknpu2_lm_infer?style=flat&label=%E2%98%85) - Open source LLM inference engine for the RK3588 NPU.
- [charsiu](https://github.com/gahingwoo/charsiu) ![stars](https://img.shields.io/github/stars/gahingwoo/charsiu?style=flat&label=%E2%98%85) - LLM runtime for Rockchip NPUs on mainline Linux.

## Let AI flash, debug and test your board

MCP servers and tools that connect an agent to real hardware.

- [embedded-debugger-mcp](https://github.com/Adancurusul/embedded-debugger-mcp) ![stars](https://img.shields.io/github/stars/Adancurusul/embedded-debugger-mcp?style=flat&label=%E2%98%85) - Debugging through probe-rs or OpenOCD for Cortex-M, RISC-V and Xtensa.
- [McuBuddy](https://github.com/cunjun/McuBuddy) ![stars](https://img.shields.io/github/stars/cunjun/McuBuddy?style=flat&label=%E2%98%85) - MCP debugging with ST-Link, J-Link, pyOCD, Keil and GDB Server.
- [jlink-mcp](https://github.com/Klievan/jlink-mcp) ![stars](https://img.shields.io/github/stars/Klievan/jlink-mcp?style=flat&label=%E2%98%85) - MCP server for J-Link, OpenOCD and Black Magic probes.
- [STM32_AutoDebug_Universal_Kit](https://github.com/TaoCosmo-Dev/STM32_AutoDebug_Universal_Kit) ![stars](https://img.shields.io/github/stars/TaoCosmo-Dev/STM32_AutoDebug_Universal_Kit?style=flat&label=%E2%98%85) - Closed-loop build, flash and on-board verification for STM32 (Chinese docs).
- [garycli](https://github.com/garycli/garycli) ![stars](https://img.shields.io/github/stars/garycli/garycli?style=flat&label=%E2%98%85) - Embedded engineering agent that goes from requirements to flashing and repair.
- [agentic-hil](https://github.com/agentic-hil/agentic-hil) ![stars](https://img.shields.io/github/stars/agentic-hil/agentic-hil?style=flat&label=%E2%98%85) - Hardware-in-the-loop checks for firmware written by coding agents.
- [platformio-mcp](https://github.com/jl-codes/platformio-mcp) ![stars](https://img.shields.io/github/stars/jl-codes/platformio-mcp?style=flat&label=%E2%98%85) - MCP server for PlatformIO.
- [serialbot](https://github.com/jerry-token/serialbot) ![stars](https://img.shields.io/github/stars/jerry-token/serialbot?style=flat&label=%E2%98%85) - Serial port assistant with a built-in MCP server for reading UART logs.
- [serial-mcp-server](https://github.com/es617/serial-mcp-server) ![stars](https://img.shields.io/github/stars/es617/serial-mcp-server?style=flat&label=%E2%98%85) - Serial port MCP server for Claude Code and other agents.
- [labwired-core](https://github.com/w1ne/labwired-core) ![stars](https://img.shields.io/github/stars/w1ne/labwired-core?style=flat&label=%E2%98%85) - Circuit and MCU firmware simulator with MCP workflows for STM32, ESP32 and RP2040.
- [logic-boole-16](https://github.com/mgwalkerjr95/logic-boole-16) ![stars](https://img.shields.io/github/stars/mgwalkerjr95/logic-boole-16?style=flat&label=%E2%98%85) - Open hardware 16-channel logic analyzer with an MCP server.

## Teach your coding agent embedded development

Agent skills, plugins and benchmarks.

- [embeddedskills](https://github.com/zhinkgit/embeddedskills) ![stars](https://img.shields.io/github/stars/zhinkgit/embeddedskills?style=flat&label=%E2%98%85) - Skills that let an assistant operate compilers, debuggers and communication buses.
- [low-level-dev-skills](https://github.com/mohitmishra786/low-level-dev-skills) ![stars](https://img.shields.io/github/stars/mohitmishra786/low-level-dev-skills?style=flat&label=%E2%98%85) - Skills for C/C++, Rust and Zig toolchains, debuggers and profilers.
- [Embedded-programming](https://github.com/wdcjx/Embedded-programming) ![stars](https://img.shields.io/github/stars/wdcjx/Embedded-programming?style=flat&label=%E2%98%85) - STM32 skill covering SPL/HAL, bare metal and FreeRTOS (Chinese docs).
- [esp32-claude-workbench](https://github.com/agodianel/esp32-claude-workbench) ![stars](https://img.shields.io/github/stars/agodianel/esp32-claude-workbench?style=flat&label=%E2%98%85) - Structured, testing-first Claude Code workflow for ESP32 firmware.
- [embedded-review](https://github.com/ylongw/embedded-review) ![stars](https://img.shields.io/github/stars/ylongw/embedded-review?style=flat&label=%E2%98%85) - Firmware code review skill: memory safety, interrupts and RTOS pitfalls.
- [mcu-skills](https://github.com/alexex1993/mcu-skills) ![stars](https://img.shields.io/github/stars/alexex1993/mcu-skills?style=flat&label=%E2%98%85) - Board-specific skills for STM32, ESP32, RP2040, nRF52840 and AVR.
- [aurora-smart-home](https://github.com/tonylofgren/aurora-smart-home) ![stars](https://img.shields.io/github/stars/tonylofgren/aurora-smart-home?style=flat&label=%E2%98%85) - Claude skills for ESPHome, Home Assistant and Node-RED.
- [AI.duino](https://github.com/NikolaiRadke/AI.duino) ![stars](https://img.shields.io/github/stars/NikolaiRadke/AI.duino?style=flat&label=%E2%98%85) - Brings Claude, ChatGPT, Gemini and local models into the Arduino IDE.
- [embedeval](https://github.com/Ecro/embedeval) ![stars](https://img.shields.io/github/stars/Ecro/embedeval?style=flat&label=%E2%98%85) - LLM benchmark for embedded firmware development.

## Design a circuit board with AI

- [kicad-happy](https://github.com/aklofas/kicad-happy) ![stars](https://img.shields.io/github/stars/aklofas/kicad-happy?style=flat&label=%E2%98%85) - KiCad design review for agents: schematics, layout, EMC, SPICE and sourcing.
- [kelvin](https://github.com/hridaya423/kelvin) ![stars](https://img.shields.io/github/stars/hridaya423/kelvin?style=flat&label=%E2%98%85) - PCB design tool in Rust that opens KiCad 10 projects and has an MCP server.
- [kicad-mcp](https://github.com/lamaalrajih/kicad-mcp) ![stars](https://img.shields.io/github/stars/lamaalrajih/kicad-mcp?style=flat&label=%E2%98%85) - MCP server for KiCad on Mac, Windows and Linux.
- [eda-agent](https://github.com/salitronic/eda-agent) ![stars](https://img.shields.io/github/stars/salitronic/eda-agent?style=flat&label=%E2%98%85) - MCP server that drives a live Altium Designer session, with optional KiCad and EasyEDA.
- [kicad-mcp-server](https://github.com/Seeed-Studio/kicad-mcp-server) ![stars](https://img.shields.io/github/stars/Seeed-Studio/kicad-mcp-server?style=flat&label=%E2%98%85) - MCP server from Seeed Studio for analysing and editing KiCad designs.
- [easyeda-copilot](https://github.com/biosshot/easyeda-copilot) ![stars](https://img.shields.io/github/stars/biosshot/easyeda-copilot?style=flat&label=%E2%98%85) - Assistant for EasyEDA that generates schematics from natural language.

## Embedded Linux and board bring-up

This section is short and needs your help.

- [sashiko](https://github.com/sashiko-dev/sashiko) ![stars](https://img.shields.io/github/stars/sashiko-dev/sashiko?style=flat&label=%E2%98%85) - Agentic code review for the Linux kernel and other systems software.
- [meta-labautomation](https://github.com/embetrix/meta-labautomation) ![stars](https://img.shields.io/github/stars/embetrix/meta-labautomation?style=flat&label=%E2%98%85) - Yocto layer for lab automation: CI runners, flashing, power control and agentic AI.

## Robots and vehicles

- [ros-mcp-server](https://github.com/robotmcp/ros-mcp-server) ![stars](https://img.shields.io/github/stars/robotmcp/ros-mcp-server?style=flat&label=%E2%98%85) - Connects Claude, GPT and other models to robots through ROS.
- [ros2_mcp](https://github.com/wise-vision/ros2_mcp) ![stars](https://img.shields.io/github/stars/wise-vision/ros2_mcp?style=flat&label=%E2%98%85) - MCP server for observing and operating ROS 2 robots.
- [nav2_mcp_server](https://github.com/ajtudela/nav2_mcp_server) ![stars](https://img.shields.io/github/stars/ajtudela/nav2_mcp_server?style=flat&label=%E2%98%85) - MCP server for controlling and monitoring robots that use Nav2.
- [CarWatch](https://github.com/ThinkOffApp/CarWatch) ![stars](https://img.shields.io/github/stars/ThinkOffApp/CarWatch?style=flat&label=%E2%98%85) - Raspberry Pi 5, a dashcam and local AI turn a car into a chat agent.

## Built with AI

Firmware and systems whose authors say in the repository description that AI wrote or helped write them.

- [bevel-os](https://github.com/andrisgauracs/bevel-os) ![stars](https://img.shields.io/github/stars/andrisgauracs/bevel-os?style=flat&label=%E2%98%85) - Windows-95-style desktop OS for one ESP32-S3 on a VGA monitor. *AI: Claude.*
- [ESP32MCPServer](https://github.com/navado/ESP32MCPServer) ![stars](https://img.shields.io/github/stars/navado/ESP32MCPServer?style=flat&label=%E2%98%85) - ESP32 MCP server that exposes connected sensors to AI models. *AI: tool not named.*
- [raiden-pico](https://github.com/AdamLaurie/raiden-pico) ![stars](https://img.shields.io/github/stars/AdamLaurie/raiden-pico?style=flat&label=%E2%98%85) - Raiden for the Raspberry Pi Pico 2. *AI: Claude Code.*
- [desk-buddy](https://github.com/joebentham/desk-buddy) ![stars](https://img.shields.io/github/stars/joebentham/desk-buddy?style=flat&label=%E2%98%85) - ESP32-S3 desk buddy that shows what your Claude sessions are doing. *AI: Claude Code.*
- [voxel-flight](https://github.com/lewtheegg/voxel-flight) ![stars](https://img.shields.io/github/stars/lewtheegg/voxel-flight?style=flat&label=%E2%98%85) - Voxel flight simulator on an ESP32-C3 and a 64x64 OLED. *AI: Claude.*
- [PopkaLinuxNothingPhone](https://github.com/PopaSpinka/PopkaLinuxNothingPhone) ![stars](https://img.shields.io/github/stars/PopaSpinka/PopkaLinuxNothingPhone?style=flat&label=%E2%98%85) - Mainline-driver Linux with a custom shell on a Nothing Phone (1). *AI: Claude.*

## Related lists

- [Awesome-Embedded](https://github.com/nhivp/Awesome-Embedded) ![stars](https://img.shields.io/github/stars/nhivp/Awesome-Embedded?style=flat&label=%E2%98%85) - General embedded programming.
- [awesome-hardware-skills](https://github.com/chopinfeng/awesome-hardware-skills) ![stars](https://img.shields.io/github/stars/chopinfeng/awesome-hardware-skills?style=flat&label=%E2%98%85) - Agent skills and MCP servers for hardware, with a verification ladder.
- [awesome-tinyml](https://github.com/AI-in-Transportation-Lab/awesome-tinyml) ![stars](https://img.shields.io/github/stars/AI-in-Transportation-Lab/awesome-tinyml?style=flat&label=%E2%98%85) - TinyML libraries, tutorials and papers.
- [tinyml-papers-and-projects](https://github.com/gigwegbe/tinyml-papers-and-projects) ![stars](https://img.shields.io/github/stars/gigwegbe/tinyml-papers-and-projects?style=flat&label=%E2%98%85) - TinyML papers and projects.
- [awesome-raspberry-pi](https://github.com/thibmaek/awesome-raspberry-pi) ![stars](https://img.shields.io/github/stars/thibmaek/awesome-raspberry-pi?style=flat&label=%E2%98%85) - Raspberry Pi tools and projects.

## Contributing

Suggestions are welcome, especially for embedded Linux and for projects built with AI. Read the [contribution guidelines](CONTRIBUTING.md) first.

Entries were selected from their public GitHub descriptions and activity in December 2026. A listing is not a security review or an endorsement, so check a project's licence and code before you flash it.
