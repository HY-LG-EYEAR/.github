# LG EYEAR

**Eyes and Ears for Proactive Smart Home Orchestration through Spatial Awareness and Multi-Agent Collaboration**

Hanyang University · Fall 2026 · CSE406 Software Engineering & ITE351 AI & Applications

EYEAR explores how room-level sensing can help smart-home appliances respond to residents' activities. Camera, microphone, and mmWave observations are combined into a home-wide World Model. Cleaning, Noise, Temperature, and Lighting agents propose actions to a central Home Orchestrator.

The system runs end to end. A physical sensor Node in Room 1 publishes semantic room state over MQTT to a broker on AWS EC2, where the World Model, the Orchestrator, an appliance simulator and the app backend run as services deployed automatically from `main`. The Orchestrator's questions are spoken back through the Node, and the mobile app enrolls family faces and voices directly on the Node (only features are stored; raw video and audio never leave the Node). Other rooms are fed by simulated Nodes, and appliances are simulated in the style of the LG ThinQ ecosystem.

## Repositories

| Repository | Purpose |
| --- | --- |
| [LG-EYEAR](https://github.com/HY-LG-EYEAR/LG-EYEAR) | Project report (Submissions C+D) and system overview |
| [eyear-node](https://github.com/HY-LG-EYEAR/eyear-node) | Room-level sensing and local perception |
| [eyear-worldmodel](https://github.com/HY-LG-EYEAR/eyear-worldmodel) | Home state and simulation |
| [eyear-orchestrator](https://github.com/HY-LG-EYEAR/eyear-orchestrator) | Agents and central orchestration |
| [eyear-app](https://github.com/HY-LG-EYEAR/eyear-app) | Expo (React Native) mobile app and Spring Boot backend |
| [eyear-team](https://github.com/HY-LG-EYEAR/eyear-team) | How the team collaborated: git-based inboxes read by each member's Claude Code agent, and the EC2 deployment configuration |

## Team

| Member | Responsibility |
| --- | --- |
| Jungbin Song | Agents, orchestration, and development management |
| Banseok Shin | Sensor Node and local perception |
| Hyochang Lee | World Model and home simulation |
| Yewon Joung | Mobile app and application backend |
