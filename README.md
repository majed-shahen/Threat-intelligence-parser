# Threat Intelligence Parser

A C++ console application that reads a log file, flags suspicious entries and writes a report. Built as the final project for the Object-Oriented Programming course (BSM204) at Kastamonu University.

## What it does

- Reads `logs.txt` line by line
- Classifies entries with simple rules: IP entries as "Malicious IP" (risk 5/5) and URL entries as "Phishing URL" (risk 4/5)
- Prints each finding and saves a report to `report.txt`

This is a learning prototype with fixed rules. A real system would check IPs and URLs against threat intelligence feeds.

## OOP design

- **Abstraction:** `BaseParser` abstract class with a pure virtual `process()`
- **Inheritance:** `DetectionEngine` extends `BaseParser`
- **Polymorphism:** `process()` is called through a `BaseParser*` pointer
- **Encapsulation:** `Threat` class holds the indicator, its type and risk level

## Files

- `Threat intelligence parser.rar`: source code
- `IEEE_Report_EN.pdf`, `IEEE_Report_TR.pdf`: project report in English and Turkish

## Tech

C++
