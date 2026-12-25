# ADEZ GAINS

SMM order website by Arnold Adez (Adez Tech Nexus), modeled on the Delix Gains KE order flow.

## Stack
- Provider API: Jeskie Panel API v2 (`https://jeskieinc.com/api/v2`) — services, add, status, balance
- Database: MongoDB (collections: users, services, orders, transactions, settings)
- Pricing: provider cost + 30% profit markup (editable in admin settings)

## Environment variables
Copy `.env.example` to `.env` and fill in your own values. Never commit `.env`.

- `MONGODB_URI` — MongoDB Atlas connection string
- `JESKIE_API_URL` — default `https://jeskieinc.com/api/v2`
- `JESKIE_API_KEY` — your Jeskie Panel API key
- `PROFIT_MARKUP_PERCENT` — default `30`
- `PORT` — default `3000`

## Status
Project scaffold. Website build in progress; orders stay pending until the Jeskie API key and MongoDB connection are configured and tested.
