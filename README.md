Personal Daily Wellness Summary Automation (n8n + Gemini + WhatsApp)

This project automates the creation of a daily wellness summary using data from Google Fit, Weather API, and Sleep data, processes it with Google Gemini, and sends a personalized message to WhatsApp using the WhatsApp Cloud API.

The workflow runs in n8n and generates a daily report that includes:

Steps taken

Calories burned

Distance

Active minutes

Sleep duration & quality

Weather summary

AI-generated personalized wellness insights

✨ Features
1. Google Fit Data Integration

Fetches:

Steps

Move minutes

Distance

Calories

Heart points

Sleep data (deep/REM/light/awake)

2. Weather API Integration

Retrieves:

Temperature

Conditions

Humidity

Wind speed

3. AI-Powered Summary (Gemini 2.0 Flash)

Uses Gemini API to convert raw metrics into:

A single, friendly message

Motivational tone

Health insights

Actionable suggestions for the day

4. WhatsApp Automation

Uses WhatsApp Cloud API to send the final summary to your personal number.
