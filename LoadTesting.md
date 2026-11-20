# Load Testing Tool

## Overview
The **Load Testing Tool** allows developers to simulate high traffic by sending a large number of HTTP requests to a specified endpoint. It supports concurrent requests and provides detailed feedback on the test's results, including the number of successful and failed requests.

## Purpose
This tool is designed to help developers and testers evaluate the performance and stability of APIs or web services under load. It provides insights into how an endpoint handles simultaneous requests and ensures that the system performs as expected under stress.


## Usage

1. Fill in the following fields:
   - **Total Number of Requests:** Total requests to send.
   - **Number of Concurrent Requests:** Number of simultaneous requests.
   - **Target URL:** URL to test (use `$ID` for random dynamic values).
2. Click **Send Requests** to start the load test.

### Results
After the test is complete, the results will display:
- Total requests sent.
- Number of successful requests.
- Number of failed requests.
- Any error that prevents the test from running.


## Request counts and time limits

Both the total request count and concurrency must be greater than zero. The tool sends the requested total even when it is not evenly divisible by concurrency, provided the test finishes within its time limit.

Each request has a five-second timeout. The entire test has a three-minute limit; once that limit is reached, the tool stops starting new requests and cancels requests still in progress. The total sent can therefore be lower than the requested total.

`$ID` is replaced independently for each request with a random integer from 1 through 100, inclusive. Values can repeat.

Successful requests have a successful HTTP status code (200–299). Other status codes, request errors, and cancellations of started requests count as failures. Individual request exception details are not listed; the results show aggregate counts.
