# 🌦️ Weather Forecast Agent

An AI-powered Weather Forecast Agent built using **Microsoft AutoGen**, **OpenAI GPT-4o**, and the **OpenWeatherMap API**. The agent can understand natural language weather queries and fetch real-time weather information for any city.

---

## Features

-  AI Agent powered by GPT-4o
-  Real-time weather data using OpenWeatherMap API
-  Tool Calling with AutoGen
-  Streaming responses
-  Displays current temperature and weather conditions
-  Supports weather lookup for any city worldwide

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Programming Language |
| AutoGen | AI Agent Framework |
| OpenAI GPT-4o | LLM Model |
| OpenWeatherMap API | Weather Data Provider |
| Requests | API Calls |
| Asyncio | Asynchronous Execution |

---

##  Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/weather-forecast-agent.git
cd weather-forecast-agent
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**Mac/Linux**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install autogen-agentchat
pip install autogen-ext
pip install openai
pip install requests
```

Or install from requirements:

```bash
pip install -r requirements.txt
```

---

##  API Configuration

### OpenAI API Key

Set your OpenAI API key:

```python
os.environ["OPENAI_API_KEY"] = "your_openai_api_key"
```

### OpenWeatherMap API Key

Get a free API key from:

https://openweathermap.org/api

Replace:

```python
OPENWEATHER_API_KEY = "your_open_weather_map_api_key"
```

with your actual API key.

---

##  Running the Project

Execute:

```bash
python Weather-Forecast-Agent.py
```

Example output:

```text
📍 Paris: Clear sky, 24°C
```

---

##  How It Works

### Step 1: User Query

```text
What is the weather in Paris?
```

### Step 2: AI Agent Analysis

The GPT-4o model determines that weather information is required.

### Step 3: Tool Execution

The `get_weather()` function calls the OpenWeatherMap API.

### Step 4: Response Generation

The agent returns a human-readable weather report.

---

##  Core Function

```python
async def get_weather(city: str) -> str:
```

This function:

- Accepts a city name
- Calls OpenWeatherMap API
- Extracts:
  - Location
  - Weather Description
  - Temperature
- Returns formatted weather information

---

##  Example Queries

```text
What is the weather in Mumbai?

Current temperature in New York?

Is it raining in London?

Show weather conditions in Tokyo.
```

---

##  Future Enhancements

- 5-Day Weather Forecast
- Weather Alerts
- Multiple City Comparison
- Voice Assistant Integration
- Streamlit Web Interface
- Telegram Bot Integration
- Multi-Agent Architecture

---

##  Sample Output

```text
User:
What is the weather in Mumbai?

Agent:
📍 Mumbai: Haze, 31°C
```

---

##  Requirements

```text
Python 3.10+
autogen-agentchat
autogen-ext
openai
requests
asyncio
```


##  Author

**Ronit Patil**



⭐ If you found this project helpful, consider giving it a star on GitHub!
