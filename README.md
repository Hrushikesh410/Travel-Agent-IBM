# Travel-Agent-IBM
An AI-driven travel planning agent that personalizes end-to-end trips—suggesting destinations, generating itineraries, recommending transport and stays, and adapting plans in real time using live data. Built on IBM Cloud with watsonx.ai and IBM Granite models for enterprise-grade reliability and scale.

Core Capabilities
Personalized trip planning from natural-language requests with preference-, budget-, and duration-aware recommendations.
Real-time itinerary adjustments based on live weather and travel conditions for hassle-free trips.
Integrated signals from maps, weather, events, and booking sources for smarter routing and choices.
Conversational UX with agent-style reasoning to explain and refine plans interactively.

Architecture & Stack
Foundation model: IBM Granite (granite-3-3-8b-instruct) via watsonx.ai for safe, enterprise-focused tasks like summarization and planning.
Agent pattern: ReAct-style reasoning in watsonx.ai Projects/Spaces with AI Service deployment.
Runtime: IBM watsonx.ai Runtime software spec runtime-24.1-py3.11 for deployment and serving.
Serverless orchestration: IBM Cloud Functions for event-driven tasks and scaling to zero for cost efficiency.
Storage/infra: IBM Cloud Object Storage and IBM Cloud services for integration and persistence.

IBM Cloud Services Used
watsonx.ai Studio and Runtime for building and deploying the agent as an AI service.
Granite models hosted on watsonx.ai with governed, enterprise-ready operations.
IBM Cloud Functions for serverless action handlers (e.g., weather fetch, re-planning triggers).
IBM Cloud Object Storage for artifacts and data handling.

Why it stands out (Wow Factors)
Live, automatic re-planning when weather or transit changes disrupt the schedule.
High-quality natural-language understanding tailored for enterprise reliability via Granite models.
Smart integrations across maps, weather, and booking data to deliver practical, context-aware itineraries.
Lightweight, cost-efficient scaling with serverless components and multitenant Granite inference options.

Outcomes
Consistently generates complete, preference-aware itineraries, with transport and stay suggestions, and adapts to live conditions to maintain trip quality.
Demonstrates how governed foundation models and serverless design reduce complexity and speed delivery of real-world travel assistance
