# UBC Calisthenics Gym - Voice Booking Agent

A voice AI agent built with VAPI and ElevenLabs, designed to handle trial
session bookings for UBC Calisthenics Gym, a real gym in Kandivali West,
Mumbai. This project demonstrates end-to-end voice agent design: identity
and persona, conversational logic, tool use, and live calendar integration.

## Demo

[Watch the demo video](https://drive.google.com/file/d/1wOBeFi9V6eNTGzNuqYUe1PNeTcnCphXS/view?usp=sharing)

The video walks through a full call with Rahul, the booking assistant:
greeting, booking a trial session, name and phone number confirmation,
directions and parking questions, and an energetic close.

## What it does

- Books, reschedules, or cancels a free 45-minute trial session
- Confirms the caller's name and phone number, repeating both back and
  re-asking until the caller confirms they are correct
- Answers questions about directions, the nearest landmark (Kandivali West
  metro station), and parking availability
- Mirrors the caller's language, responding in English or a Hindi-English
  mix depending on how the caller speaks
- Uses ElevenLabs for a natural-sounding voice

## Voice and language design

The agent uses an ElevenLabs voice selected for an Indian English accent.
Full Hindi-English code-switching (Hinglish) turned out to be a real
constraint: the transcriber I used only offered discrete "Hindi" or
"English (Indian)" language modes, not true code-switching. I tested both
and set the transcriber to English (Indian), since most callers are
expected to lead in English with Hindi words mixed in. This is disclosed
here rather than overstated, since it is a genuine limitation of the
free-tier transcription tools available, not a missing feature in the
design itself.

## Calendar integration

The agent is connected to a live calendar system, not a simulated one.

**Live during calls:** the agent's `checkAvailability` tool queries
Cal.com's real API through a Make.com automation, and can return genuine
open time slots during a conversation.

**Proven, but not yet live-call-triggered:** I also built and tested a
booking-creation flow (Make.com to Cal.com's bookings API) that
successfully created a real calendar event and triggered a real
confirmation email. This is proven working through direct testing
(screenshots below), but I ran into a timing issue with Make.com's
free-tier webhook response handling that made it unreliable when
triggered live, mid-call, by VAPI. Rather than ship something flaky, I
disclosed the limitation instead of hiding it. Wiring this fully into the
live call flow, so a caller's booking is created automatically in real
time, would be the natural next step.

### Proof: live availability check

The scenario below shows the working Make.com automation that checks real
availability on Cal.com:

<img width="887" height="408" alt="UBC Make" src="https://github.com/user-attachments/assets/6d41ab37-93f3-43b9-8f66-0ededc9b3f34" />

### Proof: real booking created

A direct test of the booking-creation call to Cal.com's API, returning a
successful response with a real booking ID:

<img width="341" height="459" alt="UBC Make Status Code" src="https://github.com/user-attachments/assets/0b001f0c-5c8f-4a30-aa27-3c4e0e6b6a15" />

### Proof: real confirmation email

The booking above generated a genuine confirmation email, independent
proof the booking was created for real, not simulated:

<img width="739" height="1600" alt="UBC calendar confirmation" src="https://github.com/user-attachments/assets/7155a68f-578a-43c1-a8b6-04329ab8a02b" />

## How it's built

- **Voice and conversation logic:** VAPI, with a custom system prompt
  (see `system-prompt.md`)
- **Voice:** ElevenLabs, Indian English accent
- **Transcription:** Deepgram
- **Calendar:** Cal.com, connected via a Make.com automation
- **Model:** GPT-4.1

## System prompt

The full system prompt is available in
[`system-prompt.md`](./system-prompt.md), including the identity, tone,
booking logic, and tool-use instructions.

## About this project

I originally built a voice booking agent for a real calisthenics gym in
Mumbai, which helped the gym handle a sudden spike in inquiries after
going viral on Instagram, linking a voice agent to automated booking for
trial sessions. This repository is a rebuilt demonstration of that same
concept, extended with live calendar integration, built to show the
approach end to end.
