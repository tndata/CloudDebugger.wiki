# REST API

## Overview
This tool provides a set of REST API endpoints designed specifically for testing purposes.

## Purpose
The aim is to offer a simple REST API that returns test data, which can be useful in a variety of testing scenarios.

## Endpoints
The available endpoints include:

- **GET /api/customers**  
  Returns a list of customers in JSON format.
  
- **GET /api/customers/{id}**  
  Returns a specific customer (ID range: 1–100) in JSON format.
  
- **GET /api/echo**  
  Returns the received request headers in JSON format.
  
- **GET /api/time**  
  Returns the current server time as a string.
