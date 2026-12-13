# Job Posting Analyzer

## Platform

web

## Stack

React, TypeScript, and Vite for the browser. Python 3.12, FastAPI, and Gemini for the application and CLI.

## Users and purpose

Help job seekers read a job ad and compare its requirements with an optional profile. Show the exact source quote for each extracted qualification.

## Operating context

Localhost first, one user, in-memory inputs/results. Gemini Free tier only with a server-side environment key. A fictional offline demonstration supports review without an API call.

## Constraints

Required and preferred qualifications stay separate. No hiring probabilities or arbitrary fit scores. Evidence validation proves text presence, not semantic correctness. No database, scraping, telemetry, paid fallback, or deployment in this iteration. Automated checks use fictional inputs and no Gemini requests.

## Brand commitment

Use the typography and layout from [Jeremy Evan's portfolio](https://jeremyevan.vercel.app/).

## Evidence

The poster reader accepts one JPEG/PNG, transcribes it through the existing Gemini provider, and requires the user to review/correct text before analysis. The text-input workflow and report schema remain compatible. Source presence is checked against reviewed text, not verified directly against the poster. No local OCR, remote image URLs, Files API, database, camera, batch or PDF support is included.

Fictional ads and profiles are provided for the demo and evaluation. The saved live reports record observed model behavior on those inputs.

## Accessibility

Keyboard-operable forms and evidence disclosures, visible focus, responsive layout, readable contrast, text alongside status colors, and reduced-motion support.
