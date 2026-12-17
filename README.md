# Cloud AI Inference Gateway & Adaptive Cost-Aware Scheduler

A project exploring smarter ways to manage AI inference requests, choose cloud backends, and schedule workloads while balancing performance and cost.

## About

Cloud AI Inference Gateway is a platform we built to bring AI inference management, cloud scheduling, and performance monitoring together in one application.

The idea is simple: different AI requests have different requirements. Some need faster responses, some need lower execution costs, and others have deadlines to meet. We wanted to explore how these requests could be handled more intelligently instead of relying on a fixed approach.

The application includes a unified inference gateway, multiple backend integrations, an adaptive routing mechanism, a workload scheduling simulator, and a dashboard to monitor everything.

One of the main parts of our work is **CA-UMOS**, our proposed scheduling algorithm that considers cost, latency, uncertainty, and deadlines when making resource allocation decisions.

## What We Built

- **AI Inference Gateway:** A common API to send and manage inference requests.
- **Multiple AI Backends:** Integrations with Mock, Groq, and OpenRouter Gemma.
- **Adaptive Routing:** Selects eligible backends based on their health and performance.
- **Scheduling Engine:** Simulates workloads and compares different scheduling strategies.
- **CA-UMOS:** Our proposed cost-aware, uncertainty-aware scheduling approach.
- **Telemetry & Analytics:** Tracks request status, latency, token usage, and estimated costs.
- **AI Intelligence:** A TF-IDF and Logistic Regression-based intent classifier.
- **Distributed Analytics:** Uses MPI and OpenMP for parallel data processing.
- **Dashboard:** A Streamlit interface to explore the different modules and monitor the application.

## CA-UMOS – Our Scheduling Approach

A major part of this project was developing **CA-UMOS (Cost-Aware Uncertainty- and Multi-Objective Scheduling)**.

Traditional scheduling strategies often focus on a particular factor, such as arrival order, priority, or deadlines. We wanted to explore an approach that considers multiple factors together.

CA-UMOS uses a weighted objective:

\[
J = 0.45L + 0.35C + 0.20U
\]

Where:

- **L** represents normalized latency.
- **C** represents normalized resource cost.
- **U** represents uncertainty.

It also incorporates deadline-related checks and uncertainty-adjusted slack when evaluating resource allocations.

We compare our approach with FCFS, Priority, Adaptive, and UA-EDF scheduling. We also perform ablation experiments by removing individual components to understand how they affect the results.

The aim is to understand how scheduling decisions can balance performance, cost, and uncertainty rather than optimizing just one metric.

## How the Application Works

```text
             Streamlit Dashboard
                      |
                      v
                 FastAPI API
                      |
            +---------+---------+
            |                   |
            v                   v
      Inference Gateway    Scheduler Engine
            |                   |
       Backend Routing     CA-UMOS & Baselines
            |                   |
            v                   v
         Telemetry          Simulation
            |                   |
            +---------+---------+
                      |
                      v
                   Analytics
                      |
                      v
                 MPI + OpenMP
```

## Tech Stack

**Python | FastAPI | Streamlit | Scikit-learn | SQLite | C++17 | MPI | OpenMP | Docker | AWS EC2**

## Running the Project

### Requirements
- Docker Desktop
- Docker Compose
- Git

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd cloud_ai_scheduler_endsem
```

### 2. Configure API keys (optional)

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
OPENROUTER_API_KEY=your_openrouter_api_key

ALLOW_PAID_ROUTING=false
ALLOW_PAID_FALLBACK=false
```

The mock backend works without external API keys.

### 3. Start the application

```bash
docker compose up -d --build
```

### 4. Open the dashboard

Once the application is running locally using Docker Compose:

Dashboard: http://localhost:8501

FastAPI Server: http://localhost:8001

API Documentation: http://localhost:8001/docs

These addresses are accessible locally on the machine running the application. They are not publicly hosted links.

To stop the application:

```bash
docker compose down
```

## Experiments

We evaluate the scheduling strategies using simulated workloads with different load levels, workload patterns, and random seeds.

The experiments use 500 requests per scenario and 30 random seeds. We look at:

- Average latency
- 95th-percentile latency
- Deadline violations
- Estimated execution cost

Ablation experiments help us understand the impact of the individual CA-UMOS components.

## Cloud Deployment

The application was also deployed using **AWS EC2**, with Ubuntu, Docker, and Docker Compose to run the API and dashboard in a cloud environment.

## A Few Notes

- Scheduling experiments use simulated workloads and resource costs.
- The mock backend generates simulated responses; it does not run a real language model.
- External inference providers may have rate limits.
- This is an academic prototype, not a production-ready cloud service.

## Team

- B Sai Preeti
- Dishi Sharma
- Josheni K S

B.Tech – Artificial Intelligence and Data Science

