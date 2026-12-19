# BlanketRun

BlanketRun is a winter donation coordination prototype that connects donors, shelters and volunteers so warm clothing and blankets reach the people who need them.

## Features

- Donation listings: donors post the warm items they want to give away.
- Shelter needs: shelters publish the items and quantities they currently need.
- Volunteer pickup claims: volunteers claim a donation and arrange pickup from the donor.
- Delivery status: every donation tracks its progress from donor pickup through to shelter delivery.

## Tech stack

- Frontend: React, TypeScript and Vite
- Backend: AWS Lambda functions fronted by Amazon API Gateway
- Database: Amazon DynamoDB
- Infrastructure/deployment: AWS SAM templates

## Local setup

Clone the repository, then run:

1. pm install
2. pm run dev

The web app then runs locally with the development server.

## Demo data

Demo data is used by default. No AWS account, API endpoint or database is required to explore the application: donation listings, shelter needs, volunteer claims and delivery statuses are all served from bundled sample data.

## Project status (honest limitations)

This is a prototype, not a production system:

- Cloud deployment is not complete yet. The AWS Lambda, API Gateway, DynamoDB and AWS SAM pieces have not been deployed, so there is no live hosted backend.
- Production authentication is not implemented yet. There is no real sign-in or authorization, so the app should not be used with real donor, volunteer or shelter personal data.
