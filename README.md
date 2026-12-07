# Vaccination Center Queue Simulation (IS-910)

![Go](https://img.shields.io/badge/Go-1.17-00ADD8?logo=go&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3%20Management-FF6600?logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A discrete-time vaccination center queue simulation in **Go** backed by **RabbitMQ (AMQP)** queues per station, alongside pseudorandom number generators and Go coursework labs. The capstone simulation models a 15.5-hour clinic workday in Tegucigalpa, Honduras, combining time-varying patient arrivals, 6-hour resource shift rotations, and per-station RabbitMQ producers and consumers.

> University coursework — UNAH IS-910 Simulation Theory (2022). Built for the Systems Engineering simulation course at the National Autonomous University of Honduras (UNAH).

## Overview

This repository collects the labs, notes, and capstone project from IS-910 (*Simulation Theory*), which focuses on modeling and evaluating complex systems computationally.

- **Capstone project — Vaccination center simulation**: evaluates patient throughput and waiting backlog for a vaccination site in Tegucigalpa, Honduras. Users configure the number of simulated days, active stations (up to 15 due to physical space), and available vaccinators/resources.
- **RabbitMQ messaging lab**: a standalone producer/consumer pair demonstrating interactive AMQP publishing and concurrent goroutine consumption.
- **Pseudorandom number generators**: CLI implementations of classical algorithms studied in class (linear congruential, middle-square, and middle-product methods).
- **Go & Docker notes**: reference guides and small exercises covering Go syntax, structs, linked-list queues/stacks, and Docker containers.

## Features

- **Minute-by-minute workday simulation (`vaccine_simulation.go`)**: steps through 930 simulated minutes per day (4:30 AM – 8:00 PM) with a midday closure from 12:00 PM to 1:30 PM.
- **Time-varying patient arrivals**: samples patient arrivals across six daily intervals with distinct thresholds and assigns each patient (`Paciente <id>`) a random service duration of 5–9 minutes (`rand.Intn(5) + 5`, targeting a 5–10 minute window).
- **6-hour shift rotation**: randomly assigns available resources (`Vacuna 1` … `Vacuna M`) to stations (`Estacion 1` … `Estacion N`, max 15) at minutes 1, 360, and 720.
- **Per-station RabbitMQ queues**: declares one non-durable queue per station (`Estacion 1` … `Estacion N`) on the default AMQP exchange, publishes patient messages on entry, consumes with `auto-ack` on completion, and deletes queues at end of day.
- **Daily operational report**: outputs interval arrival counts, station/resource counts, total arrivals, attended patients, and unattended patients at minute 930 (`vaccinev0.8.go` provides an earlier verbose variant that also computes average attention times).
- **Interactive RabbitMQ demo (`producer.go` / `consumer.go`)**: publishes manual messages, random `rsc.io/quote` sayings, timestamps, or `Resourse` structs to the `Resourse` queue and reads them asynchronously.
- **Classical PRNG implementations**: interactive CLIs for Multiplicative & Mixed Congruential (`congruential.go`), Middle-Square (`mean_square.go`), and Middle-Product (`mean_product.go`) generators.

## Architecture

### Queue topology (RabbitMQ producers, queues, and consumers)

```mermaid
flowchart LR
    subgraph SIM["Vaccination Simulation (vaccine_simulation.go)"]
        CLK["Minute Clock<br/>1..930 mins per day"]
        ARR["Patient Generator<br/>6 arrival windows"]
        WAIT["Waiting Slice<br/>NonAttendedPatients"]
        SHIFT["Shift Allocator<br/>mins 1, 360, 720"]
        PROD["Producer()<br/>AssignPatient()"]
        CONS["Consumer()<br/>Service completion check"]
    end

    subgraph MQ["RabbitMQ Broker (localhost:5672)"]
        EX["Default AMQP Exchange"]
        Q1[("Estacion 1")]
        Q2[("Estacion 2")]
        QN[("Estacion N (max 15)")]
    end

    CLK --> ARR
    CLK --> SHIFT
    ARR --> WAIT
    SHIFT -->|activates stations| PROD
    WAIT -->|next patient| PROD
    PROD -->|"publish Paciente id"| EX
    EX -->|"routing key: Estacion 1"| Q1
    EX -->|"routing key: Estacion 2"| Q2
    EX -->|"routing key: Estacion N"| QN
    Q1 -->|"auto-ack on exit"| CONS
    Q2 -->|"auto-ack on exit"| CONS
    QN -->|"auto-ack on exit"| CONS
    CONS --> REP["Daily Report and DeleteQueue()<br/>min 930"]
```

### Single-patient lifecycle

```mermaid
sequenceDiagram
    participant Clock as Simulation Clock
    participant Wait as Waiting List
    participant Prod as AssignPatient and Producer
    participant RMQ as RabbitMQ Station Queue
    participant Cons as Completion Check and Consumer

    Clock->>Wait: Generate Paciente id (5-9 min service time)
    Note over Wait,Prod: Station k is active and free (Status=true, Taken=false)
    Wait->>Prod: Pop first waiting patient
    Prod->>RMQ: Publish "Paciente id" to queue "Estacion k"
    Note over Prod,Cons: Station k locked until ArriveTime + AttentionTime
    Clock->>Cons: Minute reaches ArriveTime + AttentionTime
    Cons->>RMQ: Consume from "Estacion k" (auto-ack)
    Cons->>Cons: Mark station k free and increment attended count
```

| Component | Path | Role |
|---|---|---|
| **Vaccination simulation** | `GO/src/github.com/benedetto597/Rabbitmq-go/vaccine_simulation.go` | Main CLI simulation: manages shifts, arrivals, `Estacion 1..N` queues, and end-of-day reports. (Mirrored in `Proyecto/vacine_simulation.go`.) |
| **Verbose prototype** | `GO/src/github.com/benedetto597/Rabbitmq-go/vaccinev0.8.go` | Earlier simulation version that logs minute-by-minute events and average service times. |
| **Standalone producer** | `GO/src/github.com/benedetto597/Rabbitmq-go/producer.go` | 4-option interactive CLI publishing to the `Resourse` queue on the default exchange. |
| **Standalone consumer** | `GO/src/github.com/benedetto597/Rabbitmq-go/consumer.go` | Background goroutine consuming and printing messages from the `Resourse` queue. |
| **Broker definition** | `GO/src/github.com/benedetto597/Rabbitmq-go/docker-compose.yml` | Runs `rabbitmq:3-management-alpine` on ports `5672` (AMQP) and `15672` (Management UI). |

## Simulation model

Each simulated day spans 930 minutes (4:30 AM – 8:00 PM) with shift rotations every 360 minutes (6 hours). For example, with 5 stations and 8 resources, 5 resources staff stations during the first shift while 3 remain available for the next rotation.

Patient generation evaluates `rand.Float64()` each minute against interval-specific thresholds defined in the project specification:

| Time window | Simulated minutes | Threshold in code | Generation condition |
|---|---|---|---|
| 4:30 AM – 7:30 AM | `1 – 180` | `0.31` | `rand.Float64() > 0.31` |
| 7:31 AM – 10:30 AM | `181 – 360` | `0.46` | `rand.Float64() > 0.46` |
| 10:31 AM – 12:00 PM | `361 – 450` | `0.55` | `rand.Float64() > 0.55` |
| 12:00 PM – 1:30 PM | `451 – 540` | `0.00` | Midday break (no arrivals or assignments) |
| 1:31 PM – 6:30 PM | `541 – 840` | `0.73` | `rand.Float64() > 0.73` |
| 6:31 PM – 8:00 PM | `841 – 929` | `0.88` | `rand.Float64() > 0.88` |

## Tech stack

| Layer | Technology |
|---|---|
| Language | Go (`1.17`) |
| Message Broker | RabbitMQ (`3-management` / AMQP 0-9-1) |
| AMQP Client | `github.com/streadway/amqp` (`v1.0.0`) |
| Containerization | Docker & Docker Compose (`v3.2`) |
| Helper Package | `rsc.io/quote` (`v1.5.2`, used in `producer.go`) |

## Getting started

### Prerequisites

- **Go 1.17+**
- **Docker** (Docker Desktop on Windows)

### 1. Start RabbitMQ

Run RabbitMQ locally with the management UI enabled:

```bash
docker run -d --name rabbitmq \
  -p 5672:5672 \
  -p 15672:15672 \
  rabbitmq:3-management
```

Alternatively, start it using the included Compose file:

```bash
cd GO/src/github.com/benedetto597/Rabbitmq-go
docker compose up -d
```

AMQP is exposed on `localhost:5672` and the Management UI is available at `http://localhost:15672` (the Go programs connect to `localhost:5672` using the default RabbitMQ container credentials).

### 2. Run the vaccination center simulation

From the `Rabbitmq-go` module directory (where `go.mod` resides):

```bash
cd GO/src/github.com/benedetto597/Rabbitmq-go
go mod download
go run vaccine_simulation.go
```

> **Windows (PowerShell / CMD):** Use backslashes if needed (`cd GO\src\github.com\benedetto597\Rabbitmq-go`), then run the same `go` commands.

When prompted, enter:

1. Number of days to simulate (e.g. `1`)
2. Number of vaccination stations (`1`–`15`, e.g. `5`)
3. Number of vaccinators/resources (e.g. `8`)

To run the earlier verbose iteration instead, execute `go run vaccinev0.8.go` from the same folder.

### 3. Run the standalone producer and consumer

Open two terminals in `GO/src/github.com/benedetto597/Rabbitmq-go`:

```bash
# Terminal 1: start the consumer on queue "Resourse"
go run consumer.go

# Terminal 2: launch the interactive producer menu
go run producer.go
```

### 4. Run the pseudorandom number generators

```bash
# Linear congruential (multiplicative and mixed)
cd GO/src/github.com/benedetto597/NumerosPseudoaleatorios/Congruencial
go run congruential.go

# Middle-square method
cd ../CuadradoMedio
go run mean_square.go

# Middle-product method
cd ../ProductoMedio
go run mean_product.go
```

## Course contents

In addition to the simulation code, the repository preserves course notes and references from IS-910:

- **Docker notes** (`Docker/README.md`): container vs. VM concepts, Docker images, and basic CLI commands.
- **Go environment notes** (`GO/README.md`): `PATH` setup, `go run` / `go build`, Go modules, and installing `streadway/amqp`.
- **Course bibliography**:
  - *Simulación: Un enfoque práctico* — Raúl Coss Bu
  - *Simulación: Texto base de teoría* — Alfonso Urquía (UNED)
  - *Computer Simulation Techniques* — Thomas H. Naylor, Joseph L. Balintfy, Donald S. Burdick, and Kong Chu

## Project structure

```text
.
├── Docker/
│   └── README.md                                    # Docker fundamentals and CLI notes
├── GO/
│   ├── README.md                                    # Go setup, modules, and RabbitMQ notes
│   └── src/github.com/benedetto597/
│       ├── Rabbitmq-go/                             # Main Go module (go.mod + AMQP apps)
│       │   ├── docker-compose.yml                   # RabbitMQ 3 management service
│       │   ├── vaccine_simulation.go                # Final vaccination center simulation
│       │   ├── vaccinev0.8.go                       # Earlier verbose simulation prototype
│       │   ├── producer.go                          # Interactive AMQP producer ("Resourse" queue)
│       │   └── consumer.go                          # AMQP consumer ("Resourse" queue)
│       ├── Proyecto/
│       │   ├── README.md                            # Project spec and arrival-frequency table
│       │   └── vacine_simulation.go                 # Submission copy of the simulation
│       ├── NumerosPseudoaleatorios/
│       │   ├── Congruencial/congruential.go         # Multiplicative & mixed congruential PRNGs
│       │   ├── CuadradoMedio/mean_square.go         # Middle-square PRNG
│       │   └── ProductoMedio/mean_product.go        # Middle-product PRNG
│       ├── Exercises/                               # Factorial, date parser, linked-list queue/stack
│       ├── Examples/                                # Go structs, pointers, embedding, time, fmt
│       ├── Modules/                                 # Go module creation example
│       ├── Udemy/                                   # Go syntax and control-flow exercises
│       └── Variables/                               # Variable declaration examples
└── LICENSE                                          # MIT license
```

## Roadmap

- Reuse a single persistent AMQP connection and channel across simulation ticks instead of dialing per `CreateQueue`, `Producer`, and `Consumer` call.
- Migrate from the archived `github.com/streadway/amqp` client to `github.com/rabbitmq/amqp091-go` and read the broker URL from an environment variable.
- Add Go unit tests for arrival sampling, shift rotation (`AssignResourceStation`), and PRNG edge cases, and remove committed `.exe` binaries and `GO/pkg/` cache artifacts.

## License

[MIT](LICENSE) © 2022 Edgar Benedetto
