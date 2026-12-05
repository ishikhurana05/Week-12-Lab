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

## examples

To run an example, run 
source("bike_functions.R")
