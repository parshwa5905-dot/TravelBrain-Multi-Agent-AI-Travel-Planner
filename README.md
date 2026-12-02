

📝 Table of Contents
About
Getting Started
Usage
Troubleshooting
Contributing
Authors
Acknowledgements
🧐 About
Planning a trip usually means juggling half a dozen browser tabs — one for flights, another for hotels, a third for the weather, and a notes app where you try to fit it all into a sensible order. TravelBrain collapses that into a single conversation. You describe the trip you want in your own words, the way you'd describe it to a friend — "Plan a 10 day Europe trip from India in April, mid-range budget" — and a team of AI specialists goes and researches it. One looks into flights, another finds places to stay, another checks what the weather will be doing while you're there. Their findings are then pulled together into a single plan you can actually act on, complete with a day-by-day schedule and a cost estimate. The result is a trip plan in about a minute, rather than an afternoon of research. Each part of the trip gets its own attention:

✈️ Flights	Likely airports, airlines on the route, typical duration and fare range
🏨 Hotels	Accommodation options matched to your destination and budget
🌤️ Weather	Current conditions and the forecast, with travel advice
🗺️ Itinerary	A realistic day-by-day plan you can actually follow
💰 Budget	An estimated breakdown of what the trip will cost
Plans are saved as you go, so you can reopen a trip later and ask follow-up questions without starting over.

🏁 Getting Started
These instructions will get you a copy of the project up and running on your local machine.

Prerequisites
You'll need the following before you start:

Python 3.11
uv — used to install dependencies
A PostgreSQL database — a free Render instance works fine
API keys from the services below. All of them have free tiers:
Groq
Tavily
AviationStack
OpenWeather
Installing
Clone the repository and move into it:

git clone https://github.com/KalyanM45/TravelBrain-Multi-Agent-AI-Travel-Planner.git
cd TravelBrain-Multi-Agent-AI-Travel-Planner
Install the dependencies:

uv sync
Create a file named .env in the project root and add your keys:

# Required
GROQ_API_KEY=your_groq_key
DATABASE_URL=postgresql://user:password@host:5432/dbname

# Service keys
TAVILY_API_KEY=your_tavily_key
AVIATIONSTACK_API_KEY=your_aviationstack_key
OPENWEATHER_API_KEY=your_openweather_key

# Optional
GROQ_MODEL=openai/gpt-oss-20b
Here's what each one is for:

Variable	Required	What it's for
GROQ_API_KEY	✅	Powers the AI planning
DATABASE_URL	✅	Saves your trips so you can return to them
TAVILY_API_KEY	✅	Hotel search
AVIATIONSTACK_API_KEY	✅	Airport and airline information
OPENWEATHER_API_KEY	✅	Weather and forecasts
GROQ_MODEL	❌	Switch the AI model without editing any code
Your .env file is ignored by Git. Never commit real keys.

Now start the app:

uv run python app.py
Open http://127.0.0.1:8000 in your browser. If you see the planner with a green API connected dot at the bottom of the
