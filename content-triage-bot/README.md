# Content Triage Bot

## Problem
Incoming messages need to reach the right follow up queue without someone reading each one first.

## How it works
Google Form, then Google Sheets (watch new rows), then Gemini, then a JSON parse, then a Router with four branches: Billing Inquiry, Parent Complaint, General Info and Needs Review. Each branch adds the message to its own sheet tab.

## The prompt
"You are a message classification assistant. Classify incoming messages into exactly one of these categories: Billing Inquiry, Parent Complaint, General Info, Other. Respond with ONLY valid JSON in this exact format, with no extra text, no markdown, no greeting."

## Why it is designed this way
1. The categories are listed in full so the model cannot invent labels, because the router needs an exact text match.
2. JSON only, because a sentence before or after the data breaks the parser.
3. An Other category goes to Needs Review so unclear messages stay visible instead of being filed wrongly.

## Test results
A visiting day question was classified General Info, as expected. An admissions question was also classified General Info rather than Other.

## What would improve it
Add a dedicated Admissions category.

## How to reuse
Change the category names in the prompt and in the router, and point the sheet tabs at your own sheet.
