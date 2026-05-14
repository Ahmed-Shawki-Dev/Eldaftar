# Eldaftar: Enterprise B2B SaaS for Educational Operations

[![Next.js](https://img.shields.io/badge/Next.js-14+-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict_E2E-blue?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?style=flat-square&logo=prisma)](https://www.prisma.io/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Enterprise_Scale-47A248?style=flat-square&logo=mongodb)](https://www.mongodb.com/)
[![Zod](https://img.shields.io/badge/Zod-Schema_Validation-3E67B1?style=flat-square&logo=zod)](https://zod.dev/)

**Eldaftar** is a highly scalable B2B SaaS platform engineered to modernize and automate operations for large-scale independent educators and tutorship programs. Designed to handle throughput for **1,000+ active students per tenant**, it replaces deeply fragmented data silos with unified workflows, instant QR-based attendance, and automated financial accounting.
![Eldaftar Preview](https://i.ibb.co/jP2yZ0ZM/brave-0sl-Rfhmib4.png)

## Business Value

In the independent education sector, operational growth is often bottlenecked by administrative overhead. 
* **The Problem:** Instructors face massive data fragmentation, operational bottlenecks during class entry, and critical financial leaks due to manual tracking.
* **The Solution:** Eldaftar acts as a central nervous system. It introduces **Instant QR Attendance**, a **Unified Financial Ledger** to track payments and outstanding balances, and a **Dashboard** to give business owners immediate, actionable optics into their operational health.

## System Architecture & Edge Tech Stack

Eldaftar is built on modern web-edge architecture, maximizing serverless scalability while strictly enforcing data integrity.

* **Framework:** Next.js (App Router) prioritizing server-first rendering and edge caching.
* **Data Mutation Layer:** Next.js Server Actions. We eliminated thick client-side fetching overhead in favor of direct, secure server-side RPCs.
* **Database & ORM:** MongoDB managed via Prisma ORM for highly relational data modeling within a NoSQL environment. 
* **UI Interface:** Radix Primitives + Shadcn UI + Tailwind CSS, ensuring an accessible, highly composable, and extremely lightweight client bundle.
* **100% E2E Type Safety:** Strict TypeScript coupled with Zod schemas. From the Prisma database models to the Next.js Server Action boundaries and React forms **zero implicit `any`, zero unverified mutations, zero data leaks.**

## Engineering Triumphs

### Performance & Scale: The 200K Requests Crisis
In early production, the platform encountered a critical scaling event. A minor reactivity lifecycle bug (an infinite loop stemming from localized dependency arrays in a `useEffect` hook) cascaded across hundreds of active client sessions, resulting in a spike of **200,000+ API requests** on Vercel infrastructure in mere hours. 

Instead of a band-aid patch, we executed a structural paradigm shift:
1. **Aggressive Client-Side Deprecation:** We stripped heavy client-side standard data fetching (classic `useEffect` + fetch paradigms) and migrated 90% of data mutations and queries into **Strict Server Actions**.
2. **Deterministic Caching:** Implemented aggressive Next.js Route Cache and request memoization to neutralize redundant database hits during massive concurrency spikes (e.g., 500 students scanning entry tickets within a 10-minute window).
3. **Serverless Cost Optimization:** By moving orchestrations securely exclusively to the server and implementing optimistic UI updates, we drastically reduced Vercel compute footprint and restored predictable, linear scaling.

## Core Technical Features

* **Real-time QR Event Scanning Pipeline:** Hardware-integrated web scanner (`useHardwareScanner`) feeding directly into optimistic UI state and secure server actions (`scanTicketAction.ts`) for sub-second attendance logging.
* **Granular Financial Ledger (`/actions/Payment`)**: ACID-compliant localized transaction management, tracking student payments, ticket batches, and preventing double-spending anomalies.
* **Offline-Resilient Architecture:** Implementation of progressive strategies and localized JSON backups (`JsonBackupButton.tsx`) mapping directly into the Prisma schema for disaster recovery without data loss.
* **Role-Based Access Control (RBAC):** Centralized middleware (`middleware.ts`) enforcing strict perimeter security between Admins, Staff, Teachers, and Public route clusters.
