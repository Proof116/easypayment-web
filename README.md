# Payment Link Generator

A Node.js Express application for generating and managing automatic payment links using Stripe.

## Setup

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the root directory and add your configuration:
   ```
   PORT=3000
   STRIPE_SECRET_KEY=your_stripe_secret_key
   STRIPE_PUBLIC_KEY=your_stripe_public_key
   CLIENT_URL=http://localhost:3000
   ```

## Usage

1. Start the server:
   ```bash
   node src/app.js
   ```

2. Create a payment link by sending a POST request to `/api/payments/create-payment-link`:
   ```json
   {
     "amount": 100,
     "currency": "usd",
     "description": "Payment for service"
   }
   ```

## Features

- Generate payment links using Stripe Checkout
- Secure payment processing
- Configurable success and cancel URLs
- Error handling and logging

## Security

- Uses helmet for security headers
- CORS enabled
- Environment variables for sensitive data
- Input validation

## Development

- Follow RESTful API principles
- Use proper error handling
- Keep sensitive data in environment variables
- Follow security best practices for payment handling