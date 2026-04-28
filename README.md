<div align="center">

# Yeganeh Kaynia

**Full-Stack Engineer &nbsp;·&nbsp; AI Integration &nbsp;·&nbsp; Clean Architecture**

[![Email](https://img.shields.io/badge/yeganehkaynia%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:yeganehkaynia@gmail.com)
&nbsp;
[![GitHub](https://img.shields.io/badge/yeganehK-181717?style=flat&logo=github&logoColor=white)](https://github.com/yeganehK)

</div>

---

I'm a software engineer with experience across the full stack — from .NET Clean Architecture backends and Python async services to React, Angular, and Next.js frontends. I focus on building systems that are thoughtfully designed, not just functional: clear separation of concerns, clean APIs, and interfaces that communicate well.

Lately I've been especially interested in the intersection of AI and software systems — designing tool layers that let language models interact with real data sources and automate structured workflows.

---

## Projects

### &nbsp;[Agek](https://github.com/yeganehK/Agek) &nbsp;—&nbsp; Agentic Kanban Platform

> Orchestrate CLI-based AI agents through a structured Kanban pipeline with automated scheduling and a Model Context Protocol (MCP) API surface.

A five-stage Kanban board where each task can be assigned to a CLI agent. A built-in scheduler dispatches tasks at their configured time, captures stdout/stderr, and moves them through the board automatically. External AI tools can read and write task state through the MCP-compatible endpoint.

`Next.js 15` `TypeScript` `Prisma` `TanStack Query` `Radix UI` `Zod` `MCP`

---

### &nbsp;[CabinetDesign](https://github.com/yeganehK/CabinetDesign) &nbsp;—&nbsp; 3D Kitchen Configurator

> Design custom kitchen cabinets and layouts in the browser with a live Three.js scene that updates in real time as you configure dimensions, materials, and hardware.

Built a multi-panel editor (viewport, properties, catalog, toolbar) on top of React Three Fiber. Every UI interaction dispatches a Zustand action; the 3D scene subscribes and re-renders reactively. Cabinet geometry — doors, drawers, countertops, handles, island, appliances — is fully parameterized.

`Next.js 14` `TypeScript` `Three.js` `React Three Fiber` `Zustand` `Radix UI` `Tailwind CSS`

---

### &nbsp;[ChatGptGateway](https://github.com/yeganehK/ChatGptGateway) &nbsp;—&nbsp; Async OpenAI API Gateway

> A production-ready gateway that decouples prompt submission from result delivery using an async task queue, so high-traffic clients never block on inference.

Clients POST a prompt and get a `task_id` back immediately. Celery workers consume from Redis, call the OpenAI API, and store the result with a TTL. Clients poll `/status` then fetch from `/result`. Fully containerized; includes a health endpoint, Prometheus hook, and a CI pipeline.

`Python` `FastAPI` `Celery` `Redis` `OpenAI SDK` `Pydantic` `Docker Compose` `pytest` `GitHub Actions`

---

### &nbsp;[MarketBin](https://github.com/yeganehK/MarketBin) &nbsp;—&nbsp; AI-Powered Data Analytics Platform

> Connect any database or upload a CSV, then ask questions in plain language. The AI translates your intent into queries, runs them against the live data source, and returns the answer as a chart, table, or prose summary.

An MCP tool layer exposes `get_schema`, `execute_query`, and `sample_data` to the LLM, giving it structured access to real data without free-form code execution. The frontend streams responses via the AI SDK, renders results with Recharts and React Leaflet, and supports full RTL layout for Persian-language users.

`Next.js 15` `TypeScript` `Prisma` `MySQL · PostgreSQL · MariaDB · SQLite · CSV` `AI SDK` `MCP` `Recharts` `React Leaflet` `next-intl` `Docker` `Jest` `Vitest`

---

### &nbsp;[Pentaract](https://github.com/yeganehK/PentaractNet) &nbsp;—&nbsp; Self-Hosted File Storage Platform

> S3-inspired file storage with multi-user access control, background workers, API token authentication, and Telegram notifications — built on Clean Architecture in .NET.

The backend is split across four strict layers: Domain (entities, interfaces), Application (use cases, DTOs), Infrastructure (EF Core, repositories, background services), and API (controllers, middleware). The React frontend is a separate Vite app communicating over the same REST API.

`C#` `ASP.NET Core` `Entity Framework Core` `Clean Architecture` `JWT` `API Key Auth` `React 19` `Vite` `TanStack Query` `Tailwind CSS v4` `Docker`

---

### &nbsp;[TShirt](https://github.com/yeganehK/TShirt) &nbsp;—&nbsp; T-Shirt Design Configurator

> Select a shirt color, pick artwork, and see your design rendered on a photorealistic mockup in real time using the HTML Canvas API with precise bounding-box placement.

Implemented canvas compositing from scratch: bounding-box detection and centroid calculation determine the printable region; the placed design is scaled and centered within it. Shirt gradients derive dynamically from the selected color's RGB→HSL conversion.

`Next.js 15` `React 19` `TypeScript` `HTML Canvas API` `Tailwind CSS v4`

---

### &nbsp;[Testap](https://github.com/yeganehK/Testap) &nbsp;—&nbsp; Online Test Management Platform

> A full-stack examination system supporting question banks, configurable test assembly, timed exam execution with auto-submission, and multi-format result analytics with Excel and PDF export.

The Laravel backend uses the Repository and Service patterns within independent modules (Test, User). A rule-based engine maps answer combinations to configurable score ranges and auto-generates diagnostic reports across multiple assessment formats (MBTI, MMPI, Maslash). The Angular frontend handles timed execution via RxJS and exports results client-side with jsPDF.

`Angular 18` `TypeScript` `RxJS` `NG-ZORRO Ant Design` `Chart.js` `Laravel 11` `PHP 8.2` `MySQL` `JWT` `Laravel Queue` `Supervisor` `Docker`

---

### &nbsp;[TrackGoldPlatform](https://github.com/yeganehK/TrackGoldPlatform) &nbsp;—&nbsp; Gold Price Tracking Dashboard

> Compare spot prices, spreads, commissions, and ratings across multiple gold trading platforms in a single high-performance data grid with real-time sorting and filtering.

Integrated AG Grid Community with custom cell renderers and column definitions. The Next.js API route layer handles authentication, user profiles, and platform data aggregation. Fully RTL-compatible with the Vazirmatn typeface for Persian-language users.

`Next.js 14` `TypeScript` `AG Grid Community` `Tailwind CSS` `JWT` `pnpm`

---

## Skills

### Languages
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)

### Frontend
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Radix UI](https://img.shields.io/badge/Radix_UI-161618?style=flat&logo=radixui&logoColor=white)

### Backend & APIs
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat&logo=dotnet&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-005571?style=flat)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-6B48FF?style=flat)

### AI & Data
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat&logo=openai&logoColor=white)
![AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-000000?style=flat&logo=vercel&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=flat)
![AG Grid](https://img.shields.io/badge/AG_Grid-FF7119?style=flat)

### Databases & Queues
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=flat&logo=dotnet&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat&logo=celery&logoColor=white)

### Architecture & DevOps
![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-555555?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

<div align="center">
<sub>Always building. Always learning.</sub>
</div>
