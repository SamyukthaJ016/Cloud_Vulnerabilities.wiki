# System Architecture

## High-Level Architecture
The system is composed of a frontend dashboard, backend API, MCP servers, external security tools, and a database layer.

## Key Components
- Frontend (Dashboard & Visualization)
- Backend API (FastAPI)
- MCP Server Layer
- Cloud Scanning Tools
- PostgreSQL Database

## MCP-Based Design
MCP is used to decouple scanning logic from orchestration logic. Each cloud or tool integration runs as an independent MCP server, enabling easy extensibility.

## Benefits
- Modular architecture
- Easy tool integration
- Scalable scanning framework
- Clean separation of responsibilities
