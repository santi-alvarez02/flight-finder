# Flight Finder

A Python application that monitors flight prices and sends notifications when deals are found below your target prices.

## Overview

This project uses the Tequila Flight Search API to continuously monitor flight prices for destinations you're interested in. When a flight price drops below your specified threshold, you'll receive notifications via SMS (Twilio) and email.

## Features

- **Automated Price Monitoring**: Searches for flights from Miami (MIA) to multiple destinations
- **Smart Search**: If direct flights aren't available, searches for flights with up to 2 stopovers
- **Dual Notifications**: Sends alerts via both SMS and email when deals are found
- **Google Sheets Integration**: Manages destination lists and user data through Sheety API
- **Flexible Date Range**: Searches flights from tomorrow up to 6 months out
- **Trip Duration**: Finds round-trip flights with 7-28 night stays

## Project Structure

- `main.py`: Entry point that coordinates the data fetching and flight searching
- `flight_search.py`: Handles API calls to Tequila and initiates notifications
- `flight_data.py`: Data class for storing flight information
- `data_manager.py`: Manages Google Sheets integration via Sheety
- `notification_manager.py`: Sends SMS and email notifications

## How It Works

1. The app pulls destination data from your Google Sheet
2. For each destination, it searches for the cheapest round-trip flight
3. If a flight is found below your target price, it sends notifications
4. The app handles both direct flights and flights with stopovers
5. All users in your Google Sheet receive email notifications

