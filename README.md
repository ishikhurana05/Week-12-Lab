# bike_functions.R

# Bike-share request model

This repository models when users arrive at bike-share stations to request trips, 
then simulate those requests. We will model requests for each origin-destination 
pair with an independent non-homogeneous Poisson process (NHPP). Assume its rate 
is constant within each hour of the day and that this hourly pattern repeats each 
day.

## functions

- estimate_arrival_rates(): estimates hourly arrival rates from observed trips and bike
availability
- simulate_arrivals(): use the estimated rates to simulate user arrivals
- allocate_proportional(): splits a fleet into bikes per station proportional to weights
  so the total number is the fleet size
- make_placements(): creates the even and demand starting placements for fleet size
- run_placement(): runs one day of requests against a starting placement and returns
  requests served
- evaluate_placement(): returns number of requests served and total for a placement
  on one day of requests
- compare_placements(): simulates multiple days and evaluates both placements each day
for the same request
- summarize_results(): creates a summary table, paired difference, and boxplot of
- requests served per day

## examples

To run an example, run 
source("bike_functions.R")
