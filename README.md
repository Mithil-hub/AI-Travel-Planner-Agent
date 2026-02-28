# AI Travel Planner Agent

A LangGraph-powered ReAct agent that generates complete travel itineraries using real-time data from multiple tool APIs.

![LangGraph](https://img.shields.io/badge/LangGraph-ReAct%20Agent-blueviolet?style=flat)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat&logo=fastapi)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?style=flat&logo=streamlit)

---

## Architecture

![Agent Graph](my_graph.png)

```
User Query → FastAPI → LangGraph ReAct Agent → Tools → Response
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
        WeatherTool     PlaceTool      CalculatorTool
        (OpenWeather)  (Google+Tavily) (Expense/Budget)
                                           │
                                    CurrencyTool
                                    (AlphaVantage)
```

---

## Tools

| Tool | API | Function |
|---|---|---|
| `WeatherInfoTool` | OpenWeatherMap | Current weather + 5-day forecast |
| `PlaceSearchTool` | Google Places + Tavily (fallback) | Attractions, restaurants, transport |
| `CurrencyConverterTool` | AlphaVantage | Real-time exchange rates |
| `CalculatorTool` | — | Hotel cost, daily budget, trip total |

---

## Stack

`LangGraph` · `LangChain` · `FastAPI` · `Streamlit` · `Groq (DeepSeek-R1)` · `OpenAI (o4-mini)`

---

## Quick Start

```bash
git clone https://github.com/Mithil-hub/AI-Travel-Planner-Agent.git
cd AI-Travel-Planner-Agent
pip install -r requirements.txt
```

Add your API keys to `.env`:
```
OPENWEATHERMAP_API_KEY=
GPLACES_API_KEY=
EXCHANGE_RATE_API_KEY=
GROQ_API_KEY=
OPENAI_API_KEY=
TAVILY_API_KEY=
```

```bash
# Start backend
uvicorn main:app --reload --port 8000

# Start frontend (new terminal)
streamlit run streamlit_app.py
```

---

## Example Output

> *"Plan a 5-day trip to Tokyo under $2000"*

Agent calls: `get_weather_forecast` → `search_attractions` → `search_restaurants` → `convert_currency` → `calculate_total_expense` → returns full day-by-day itinerary with cost breakdown.

---

