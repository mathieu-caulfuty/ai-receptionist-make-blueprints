# AI Voice Receptionist — Make.com Automation Blueprints

A production-ready suite of **5 modular Make.com webhook scenarios** designed to power an AI Voice Receptionist (Retell AI / Vapi) with full appointment lifecycle management and automated CRM logging.

## System Flow

    [ Inbound Phone Call ]
              │
              ▼
    [ AI Voice Receptionist ]
              │
              ├──► check_availability.json     ──► Google Calendar (Slot Lookup & Filtering)
              ├──► book_appointment.json       ──► Google Calendar + Gmail Confirmation
              ├──► reschedule_appointment.json ──► Google Calendar Update + Routing
              ├──► cancel_appointment.json     ──► Google Calendar Cancellation + Routing
              └──► crm_track_event.json        ──► Notion CRM (Call & Event Logging)

---

## Included Blueprints

| Blueprint | Trigger | Connected Services | Purpose |
| :--- | :--- | :--- | :--- |
| `blueprints/check_availability.json` | Custom Webhook | Google Calendar, Routers | Queries calendar availability for requested dates/times and returns open slots to the voice agent. |
| `blueprints/book_appointment.json` | Custom Webhook | Google Calendar, Gmail | Creates a confirmed calendar event with caller details and sends an automated confirmation email. |
| `blueprints/reschedule_appointment.json` | Custom Webhook | Google Calendar, Routers | Locates an existing appointment, validates the new time slot, and updates the booking. |
| `blueprints/cancel_appointment.json` | Custom Webhook | Google Calendar, Routers | Finds and cancels an existing appointment cleanly with structured status responses back to the agent. |
| `blueprints/crm_track_event.json` | Custom Webhook | Notion | Logs call outcomes, booking actions, and customer metadata into a Notion CRM database. |

---

## Design Principles

- **Modular Single-Responsibility Webhooks:** Each action is isolated in its own scenario so the voice agent can call tools deterministically without bloating a single monolith workflow.
- **Structured Webhook Responses:** Every scenario returns clean JSON payloads so the voice agent can confirm actions or handle edge cases (e.g., unavailable slots, missing bookings) naturally in real time.
- **Tool-Agnostic Integration:** Works with Retell AI, Vapi, or any voice/chat agent capable of HTTP tool calls.

---

## How to Import into Make.com

1. Create a new scenario in Make.com.
2. Click the **More (`...`)** menu on the bottom toolbar and select **Import Blueprint**.
3. Upload any `.json` file from the `blueprints/` folder.
4. Connect your own **Google Calendar**, **Gmail**, and **Notion** accounts, copy the generated Webhook URL, and paste it into your voice agent's tool configuration.

---

## Connect

- **Live Portfolio (with interactive AI Voice Agent):** [mathieu-caulfuty.vercel.app](https://mathieu-caulfuty.vercel.app)
- **LinkedIn:** [linkedin.com/in/caul-m](https://www.linkedin.com/in/caul-m)