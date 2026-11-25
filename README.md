
# DJ Setlist Optimization Using MILP

## Project Overview

This project uses Mixed-Integer Linear Programming (MILP) to optimize a DJ setlist using Spotify music data.

The objective is to maximize total song popularity while satisfying constraints on duration, BPM, energy, danceability, and artist diversity.

## Tools and Technologies

- Python
- CVXPY
- Gurobi Optimizer
- NumPy

## Optimization Model

### Objective
Maximize the total popularity of selected songs.

### Constraints
- Number of songs: 30–50
- Total duration: 110–125 minutes
- Maximum BPM spread: 10
- Maximum energy spread: 0.20
- Maximum danceability spread: 0.20
- Maximum song duration spread: 90 seconds
- At most one song per artist

Selected songs are sorted by BPM after optimization.

## Team Members

- Claudio Llaque Diaz
- Dimitri Panagis
- Lina Yang

## Course Information

The Ohio State University  
ISE 3230 – Systems Modeling and Optimization for Analytics  
Autumn 2026
