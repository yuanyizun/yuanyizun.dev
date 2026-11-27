---
title: Do you have experience with microservices and Kubernetes?
order: 15
label: Microservices / Kubernetes
---

## Question

Do you have experience with microservices and Kubernetes?

## Answer

I know what they are and when you’d reach for them. Microservices split a system into smaller services that can scale and deploy independently. Kubernetes orchestrates containers across a cluster — scheduling, networking, health checks, rollouts.

In my recent work we rarely used that setup, mainly because the business didn’t need that level of complexity. Most of what we built sat well in a more monolithic Laravel app with background jobs.

We did run a few services in Docker though. Those were deployed with Docker Compose rather than managed by Kubernetes — enough for the environments we had, without taking on cluster operations we didn’t need yet.

So I’m comfortable with containers and the concepts behind microservices and Kubernetes. I just haven’t been running production workloads on K8s day to day, because Compose covered what we needed.
