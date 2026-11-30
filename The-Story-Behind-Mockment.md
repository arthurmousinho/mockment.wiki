## How It All Started

Mockment began with a question during the development of another side project: 
> _how could I test payment integrations entirely within my local development environment?_

I wanted to better understand the engineering behind payment systems and explore the challenges involved in building applications that depend on financial operations.

Payment integrations involve much more than successful or declined transactions. They introduce challenges related to asynchronous processing, recurring billing, state management, event-driven communication, idempotency, and consistency across systems.

Rather than studying these concepts exclusively through existing payment providers, I decided to explore them by building a simulation environment from scratch.

That was the starting point for Mockment.

## The Inspiration

One of the main inspirations behind Mockment was MailCatcher, a tool I discovered while studying at [curso.dev](https://curso.dev/), created by [Filipe Deschamps](https://github.com/filipedeschamps).

What interested me was not necessarily its functionality, but the philosophy behind it: replacing an external dependency with a local development tool that provides greater control over the development and testing experience.

This led me to consider whether a similar approach could be applied to payment integrations.

What if developers could add a payment gateway simulator to their existing Docker Compose configuration and start experimenting with financial workflows as part of their local infrastructure?

That idea became the foundation of Mockment's local-first approach.

## From an Experiment to a Developer Tool

Mockment started as a personal engineering experiment. As its development progressed, the project began to take shape as a developer tool with a broader purpose.

The goal became to provide an environment where developers could explore payment behaviors, reproduce different integration scenarios, and observe how their applications respond to simulated financial events.

Instead of attempting to reproduce an entire financial infrastructure, Mockment focuses on the interactions between applications and payment gateways.

The project prioritizes control, accessibility, simplicity, and developer autonomy.

## Learning Through Engineering

Beyond its practical applications, Mockment remains a learning-oriented project.

Its development provides an opportunity to explore software engineering concepts such as:

- Software architecture and domain modeling.
- REST API design.
- Event-driven communication.
- State machines and resource lifecycles.
- Asynchronous processing.
- Time-dependent operations.
- Developer experience.
- Architectural decisions and trade-offs.

Each feature represents an opportunity to investigate a problem, evaluate possible solutions, and understand the consequences of engineering decisions.

## What Mockment Is Not

Mockment was never intended to become a real payment processor or a replacement for production payment gateways.

Its purpose is to simulate financial workflows exclusively for development, testing, and educational purposes.

No real financial transactions should be performed through Mockment, and no real customer or sensitive payment data should be used within its environment.

## Looking Ahead

Mockment is an evolving project.

Its direction is guided by continuous experimentation, technical curiosity, and the ambition to make payment integration development more accessible and controllable.

The project is not only about building a payment gateway simulator. It is also about understanding the engineering behind payment systems by building, questioning, experimenting, and learning.

## References

- [[Mockment — GitHub Repository](https://github.com/arthurmousinho/mockment)](https://github.com/arthurmousinho/mockment)
- [[The original introduction to Mockment — LinkedIn](https://lnkd.in/p/dbwjfcux)](https://lnkd.in/p/dbwjfcux)