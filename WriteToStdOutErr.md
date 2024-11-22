# AzureTraining
For our Azure Training classes
# Write a Message to Standard Output and Error Stream

## Overview
This tool provides a simple way to write messages directly to the **standard output (STDOUT)** and **standard error (STDERR)** streams. It helps you test how your application’s logging setup captures and handles these outputs.

## Purpose
Modern applications often use logging frameworks to manage application logs. However, at the system level, every application has two basic output streams:
- **STDOUT**: Used for standard messages or normal application output.
- **STDERR**: Used for error messages or diagnostic information.

This tool allows you to send messages to each stream independently, letting you observe how your logging system captures and processes them. This is particularly useful for debugging logging configurations or comparing how different output streams are handled.


## Use Cases
1. **Testing Logging Systems**:
   - Validate how your application’s logging setup captures and distinguishes between STDOUT and STDERR messages.
   - Confirm if logs from different streams are written to the appropriate destinations (e.g., file, console, monitoring tools).
   
2. **Debugging Stream Behavior**:
   - Understand how your infrastructure (e.g., Docker, Kubernetes) handles these streams.
   - Verify if STDOUT and STDERR are redirected, combined, or processed differently.

3. **Comparison of Output Formats**:
   - Compare messages written directly to streams with those generated through logging frameworks to identify differences in formatting or metadata.


## Key Points to Remember
1. **Direct Stream Writing**:
   - Messages written directly to STDOUT and STDERR bypass any logging frameworks. This means:
     - No structured logging (e.g., JSON format).
     - No log levels or timestamps unless explicitly added.
   - These messages may appear differently in your log outputs compared to messages created by logging libraries.

2. **Behavior of STDOUT and STDERR**:
   - Many systems or frameworks (e.g., Docker, Kubernetes) merge STDOUT and STDERR into a single log stream for convenience.
   - While this tool captures and logs both streams in a similar way, it’s important to remember that in production setups, the distinction between STDOUT (normal messages) and STDERR (errors) can influence log handling, alerting, and debugging workflows.

