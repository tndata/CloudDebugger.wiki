# Webhooks

## Overview
The tool provides multiple webhook endpoints, designed to accept incoming requests, process them, and optionally send callback responses. The tool also supports various validation mechanisms, such as Cloud events and Event Grid schema validation.

![image](https://github.com/user-attachments/assets/9cb5ae0f-f5fc-45d8-9ac2-cb616d7eb89e)


## Purpose
The primary purpose of the webhook service is to receive HTTP POST and OPTIONS requests from external systems, log the requests, and optionally send back validation responses. The service can simulate errors to facilitate testing scenarios, making it ideal for validating integration workflows with external systems.

## Internals
The service offers four main webhook endpoints:

* /Hook1
* /Hook2
* /Hook3
* /Hook4

All of these endpoints share the following characteristics:

* Accept HTTP POST and OPTIONS requests.
* Log the incoming request details, including headers, body, and metadata.
* Optionally send a callback request back to the caller for validation purposes.
* Support for Cloud events and Event Grid schema validation.

## Validation requests
Some services perform a validation step before sending data to our webhook to confirm that we own and control the webhook destination. During this process, our service responds to the initial validation request by sending a callback request back to the originating service, confirming the webhook. This confirmation process is logged, indicating whether the validation was successful or not, ensuring that the service correctly registers our webhook and continues to send data as expected.

![image](https://github.com/user-attachments/assets/72a10d2d-f1d8-40f5-bdea-9ca4ae19e024)


## Sample test requests
In the **\Features\WebHooks\TestRequests** folder, you can find various test requests you can run against this service.

## Failure simulations
Each webhook endpoint can be configured to simulate a failure response. When this feature is enabled, the webhook will respond with an **HTTP 500 Internal Server Error** on every request.

![image](https://github.com/user-attachments/assets/fbee3dda-309c-49fb-bc87-c3dcae98666c)



## WebHooks overview page
This tool provides a real-time visual display of events received by the four webhook endpoints. This page uses SignalR for real-time data updates, ensuring that as new events are received, they are immediately displayed in their respective sections on the page.

The table is structured to represent each of the four webhooks separately:

* Webhook 1
* Webhook 2
* Webhook 3
* Webhook 4

![image](https://github.com/user-attachments/assets/719e6ac5-241b-4223-841a-c656aa07e7c5)

Each webhook is represented by its own section on the page. Incoming events are categorized and displayed with their content, and the subject of each event is color-coded to provide visual differentiation.

![image](https://github.com/user-attachments/assets/ed9d4621-588b-4e1c-af4b-f91950ef500f)
