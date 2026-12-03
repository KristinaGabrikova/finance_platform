# Five Rivers Hotels – Finance Data Platform

Portfolio project: a finance data platform with AI agents for a fictional hotel chain.
Five Rivers Hotels is not a real company and all data is generated.

## The company

Five Rivers Hotels runs 7 hotels in 5 Central European countries. Every hotel stands on a river.

| Hotel | Country | River | Currency |
|---|---|---|---|
| Prague | Czechia | Vltava | CZK |
| Brno | Czechia | Svratka | CZK |
| Bratislava | Slovakia | Danube | EUR |
| Vienna | Austria | Danube | EUR |
| Salzburg | Austria | Salzach | EUR |
| Kraków | Poland | Vistula | PLN |
| Budapest | Hungary | Danube | HUF |

## Problem

The CFO describes the situation like this:

- Month-end close takes five working days.
- Controlling downloads exports from the booking and payment systems by hand and converts currencies in Excel.
- Nobody can quickly explain why invoices do not match received payments.
- Refunds and chargebacks get lost.
- A question like "Why did revenue drop in one hotel?" takes two days to answer.

## Goal

- A faster and reliable month-end close.
- Invoices, payments, refunds and chargebacks reconciled automatically, in one reporting currency.
- An AI agent that answers the CFO's questions immediately, using only tested data.
- Agents that help build and run the platform. People design and review; every change goes through a pull request.

## Planned stack

Python (uv) · Snowflake · dbt Core · GitHub Actions · Docker · Claude Code · Claude Agent SDK · MCP

## Status

Phase 0 – setup. The project runs until July 2027.

## Local environment

| Tool | Version |
|---|---|
| macOS | Apple Silicon |
| Python | 3.13 (managed by uv) |
| uv | 0.13 |
| Git | 2.56 |
| Docker Desktop | 4.101 |