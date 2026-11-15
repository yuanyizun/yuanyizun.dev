---
title: Tell me about a project you built - (React)
order: 13
label: React
---

## Question

Tell me about a project you built - (React)

## Answer

- Used React and TypeScript to build blocks for WordPress themes
- Built a Node.js Express proxy in TypeScript to serve advertising assets for Momentum Media brand websites
- Built an Angular and TypeScript advertisement component for ad delivery
- Recently built a Next.js e-commerce storefront and personal portfolio sites with React and TypeScript

### What

One of the projects I built was a Next.js full-stack e-commerce storefront as a personal project.

### Situation

I wanted a storefront with a dynamic product catalogue, secure server-side checkout, and asynchronous order fulfilment — without exposing pricing or API credentials on the client.

### Plan

I built it with Next.js, React, TypeScript, and Tailwind CSS, with PostgreSQL and Prisma ORM for the data layer and Stripe for payments.

### Action (in this project)

- Used Server and Client Components, Suspense, and cache revalidation for dynamic catalogue rendering
- Implemented server-side checkout mutations so pricing validation and API credentials stayed on the server
- Added asynchronous Stripe webhook fulfilment with payload validation, signature verification, idempotency checks, and atomic inventory updates

### Result

The storefront handles catalogue rendering and checkout end to end, with a secure server-side payment flow and reliable webhook-based order fulfilment.
