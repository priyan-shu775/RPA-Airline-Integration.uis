# Airline Compensation Agent

An agentic AI automation built in UiPath Studio Web to handle airline compensation requests received by email.

## How it works
1. Picks up Gmail messages with "compensation" in the subject.
2. Passes the email details to an AI agent.
3. Reads passenger data from Google Sheets.
4. Checks eligibility against the compensation rules.
5. Sends a reply to the sender.

## Cases covered by the rules
- Flight delay
- Flight cancellation
- Baggage delay
- Baggage loss

## Tools used
UiPath Studio Web, UiPath Agents, Gmail, Google Sheets, JSON

## Note
This is a learning project. The compensation rules are sample rules and not official airline or government policy.
