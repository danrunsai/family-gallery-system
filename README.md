# Family Gallery System

A static, per-family photo gallery system built for a real wedding with 3,000+ photos.

## Problem
One combined photo set, multiple families. Each family should see only the photos relevant to them, with a private link and passcode, plus print selection.

## How it works
- Local face detection and clustering over the full photo set
- Human review tool: name the face clusters, assign photos to groups
- Master organizer: multi-select group assignment, remove/move photos
- Static site generation: one gated gallery per group
- Edge worker gate: passcode checked server-side, unguessable per-group routes
- Download and print-selection handoff built in

## Stack
Python, local face embeddings, static HTML generation, Cloudflare Pages + Workers.

## Privacy
All face processing runs locally. No photos leave the machine. This repo contains no photos, no names, and no passcodes; demo data is placeholder only.
