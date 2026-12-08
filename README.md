# ComputeMint: a student GPU compute service

I built ComputeMint so students can submit model training or transcription jobs without giving arbitrary code access to my laptop. It is a small beta; performance, pricing, and payment readiness still need real-world validation.

## Problem and users

Students need a simple way to run GPU workloads and collect their files. ComputeMint checks each request against an approved workload template, schedules it on one GPU, and returns the output. Students use the service; I operate it and retain priority for my own GPU work.

## Architecture

```mermaid
flowchart LR
    Student[Student browser] --> Web[Public app]
    Web --> DB[(Accounts, credits, jobs)]
    Web --> Queue[Scheduler]
    Queue --> Worker[Worker agent]
    Worker --> Podman[Rootless job container]
    Podman --> GPU[GPU]
    Podman --> Results[Output files]
    Results --> Student
    Owner[Owner controls] --> Worker
```

The static information site is [computemint.online](https://computemint.online). In the beta, the app, database, and worker run on one machine.

## How a job runs

A student signs in, selects a template, provides validated inputs and parameters, and submits a job. The scheduler queues it; the worker claims it and launches the approved image with access only to that job’s files. The worker stops jobs that exceed configured limits, collects output files, and makes the results available to the student.

## Security

Jobs run as a non-root user in rootless containers, with no network, dropped capabilities, a read-only system filesystem, and CPU, memory, process, runtime, and output limits. Images must be approved and pinned to known digests. Admin access is separate from the public app and requires a password plus TOTP two-factor authentication. New accounts need approval before running jobs or buying credits.

This reduces risk but does not make a consumer GPU a hard security boundary: VRAM is monitored, not strictly isolated, and kernel or driver flaws remain possible.

## Breakage, lessons, and numbers

A worker install linked to a path in my home that its dedicated account could not read. Later, a backend/worker protocol mismatch stopped them communicating. I learned to test the installed service with its real account and matching components, not just the checkout.

The documented beta uses one RTX 5090. Its defaults include a six-hour job limit, 2 GB upload cap, 5 GB output cap, and 72-hour result retention; these are configuration values, not performance guarantees. Result files transfer in 8 MB pieces with a checksum.

Building this taught me that scheduling, isolation, failure handling, and clear errors matter as much as starting a model. I also learned to state hardware limits honestly.
