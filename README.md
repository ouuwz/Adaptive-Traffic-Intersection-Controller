# Adaptive Traffic Intersection Controller

A simple traffic simulation project written in C. It adjusts green signal timings based on the number of vehicles waiting at each approach and compares adaptive traffic control with traditional fixed-time signals.

## Features

- Add or remove up to 10 traffic approaches.
- Adjust green signal timings based on queue length.
- Simulate vehicle arrivals using random inputs.
- Run adaptive and fixed-time simulations.
- Track vehicle count, waiting time and traffic flow.
- View event logs and save simulation results.

## How It Works

The program calculates green signal time based on the number of vehicles waiting at each approach. Roads with heavier traffic receive longer green signals, ranging from 10 to 60 seconds.

Each simulation runs for 300 seconds, with new vehicles arriving every 10 seconds.

## Getting Started

Compile the program using GCC:

```bash
gcc main.c -o traffic_controller
```

Run the program:

```bash
./traffic_controller
```

For Windows:

```bash
traffic_controller.exe
```

## Concepts Used

- Structures and arrays
- Pointers and dynamic memory allocation
- Functions and control statements
- File handling
- Adaptive algorithms

## Results

The program displays vehicle throughput, estimated waiting time and remaining traffic. Results are saved in `traffic_results.txt`.

## About

Built as an academic C programming project to explore adaptive traffic management through a simplified simulation.
