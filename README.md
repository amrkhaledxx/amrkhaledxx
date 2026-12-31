# Amr Khaled

**Computer science student · Python backend development · Applied AI**

I'm looking for a software engineering internship where I can work on backend systems. My projects connect an Arabic storefront, a Windows voice assistant, and a dashboard that tells me when either one stops responding.

[ServicePulse](https://github.com/amrkhaledxx/ServicePulse) · [TechStore](https://github.com/amrkhaledxx/TechStore) · [Nexus AI integration](https://github.com/amrkhaledxx/ServicePulse/tree/main/integrations)

## Selected projects

### ServicePulse · Real-time monitoring

I built a bilingual dashboard that checks two HTTP services and a desktop app every 10 seconds. When I stopped DemoAPI, seven checks failed in a row. The monitor opened one incident, showed that TechStore was still responding, and closed the incident on the first successful check.

**Python · FastAPI · PostgreSQL · Redis · WebSockets · Docker Compose**

[How it works](https://github.com/amrkhaledxx/ServicePulse#how-it-works) · [Recovery test](https://github.com/amrkhaledxx/ServicePulse/blob/main/tests/test_monitoring.py) · [25 automated tests](https://github.com/amrkhaledxx/ServicePulse/tree/main/tests)

### TechStore · Arabic e-commerce application

What happens if a customer retries checkout? I used a request ID so the server returns the original receipt without creating a second order. A PostgreSQL transaction checks stock, records item prices, updates inventory, and clears the cart.

**FastAPI · SQLAlchemy · PostgreSQL · JavaScript**

[Storefront and admin features](https://github.com/amrkhaledxx/TechStore) · [Checkout code](https://github.com/amrkhaledxx/TechStore/blob/main/backend/orders.py)

### Nexus AI · Windows voice assistant

I built a desktop assistant with local speech recognition and language-model inference. A Qt timer writes a timestamp every three seconds so ServicePulse can detect a stalled interface without reading conversations.

**Python · PySide6 · faster-whisper · Ollama**

[Heartbeat code](https://github.com/amrkhaledxx/ServicePulse/blob/main/integrations/nexus_heartbeat.py) · [Integration tests](https://github.com/amrkhaledxx/ServicePulse/blob/main/tests/test_nexus.py)

## Training

**Appout ITS · AI Engineering Trainee · 2026**

I completed a one-month training program on AI fundamentals, backend development, and chatbot design and earned a certificate of completion.

<details>
<summary>Earlier projects</summary>

- **JARVIS** — A voice assistant prototype with a FastAPI backend and desktop commands.
- **Car Rental System** — A PHP and MySQL app for reservations, fleet management, and payments.
- **Image Transformation** — A Python tool for scaling, rotating, reflecting, and shearing images.
- **Email Client** — A Python application for composing and sending email over SMTP.

</details>
