**Team Members**
Member 1 - Maris
Member 2 - Laila
Member 3 - Jihad

**Project Description**
A web application integrated with a Discord bot that monitors a specific weather channel. When a user posts a message requesting weather for a location, the bot fetches real-time weather data from an external API and responds in the same thread with the requested information.

**Problem Statement**
People in Discord communities often want quick weather updates without leaving the chat. This app solves the problem by providing instant, accurate weather information directly in Discord, making it convenient for gamers, remote teams, and social groups.

**API Selection**
API Name: OpenWeather API
API Documentation: https://openweathermap.org/api
Why this API? It provides comprehensive weather data, is widely used, has clear documentation, and offers a free tier suitable for development.

**Core Features (MVP)**

Monitor messages in a specific Discord channel.
Detect weather-related requests (e.g., “weather in Riga”).
Fetch current weather data for the requested location.
Respond in the same thread with temperature, conditions, and humidity.
Handle errors gracefully (invalid location, API issues).

**Development Environment**

IDE: Visual Studio Code (VS Code) for coding and debugging.
Automation/Integration: Make.com for workflow automation (optional).
Runtime: Node.js for bot and API integration.
Version Control: GitHub for repository and collaboration.
Package Manager: npm for dependencies.
Environment Variables: .env file for API keys (never commit real keys).
