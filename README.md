# Backend-API-Mock-for-USSD: a mock telco backend for USSD flows

**A small Express + MongoDB API that mimics a mobile operator's offer, subscription and balance services, so a USSD menu or integration layer can be built and tested without a live charging system.**

It was written for USSD integration training: the USSD side asks for offers in a package group, the customer picks one, and the mock deducts the price from a stored balance.

## What it does

- **Query offers**: return the voice, data or SMS packages for a package group, in the customer's language, together with their account balance.
- **Subscribe**: validate the offer, check the balance, block double subscriptions, then add the package and deduct its price.
- **Check balance**: return the balance, subscribed packages and their total price.
- **Telco-style result codes**: `604` offer not found, `607` insufficient balance, `608` customer not found, `609` already subscribed, next to normal HTTP codes.
- **Seed data**: scripts that load sample packages (groups `1` voice, `2` data, `3` SMS) and sample customers.

## Endpoints

The server listens on port `3000`. A Postman collection is in [`Collection/`](Collection/).

| Method | Path | Body / params | Description |
|---|---|---|---|
| `POST` | `/offers` | `{ serviceId, useCase, serviceSpecification: [{ name: "packageGroupId", value }, { name: "languageId", value }] }` | Offers for a package group plus the customer's balance. `languageId` falls back to the customer's own |
| `POST` | `/subscriptions/add` | `{ offerId, serviceId }` (`offerId` is the package's MongoDB `_id`) | Subscribe the customer and deduct the price |
| `GET` | `/balance/:serviceId` | | Balance, subscribed packages and their total price |

Example:

```bash
curl -X POST http://localhost:3000/offers \
  -H 'Content-Type: application/json' \
  -d '{"serviceId":"251711111111","useCase":"query","serviceSpecification":[{"name":"packageGroupId","value":"1"}]}'
```

## Tech stack

Node.js, Express 4, Mongoose 7 (MongoDB).

## Run it locally

You need Node.js 18+ and a local MongoDB.

```bash
npm install
node index.js      # http://localhost:3000, uses mongodb://localhost:27017/TibcoTest
```

To load the sample data, run the seed scripts. They connect to `mongodb://localhost:27018/TibcoTest` (note the port), so either run MongoDB on 27018 or change the `uri` at the top of each script to match `index.js`:

```bash
node models/DummyData/dummyData.js    # packages
node models/DummyData/DummyUsers.js   # customers
```

The MongoDB connection strings are set in the code; there are no environment variables.

A `DockerFile` builds one image with MongoDB and Node.js 18 that starts `mongod` and `node index.js` together.

## Project layout

```
index.js                      API: offers, subscriptions, balance
models/package.js             Package schema (packages collection)
models/customer.js            Customer schema with CurrentOffers (customers collection)
models/DummyData/dummyData.js seeds sample packages
models/DummyData/DummyUsers.js seeds sample customers
packagesList.json             sample package list in JSON
Collection/                   Postman collection for the three endpoints
DockerFile                    single-container MongoDB + Node image
```

## Related

- [telegram-ussd-delight](https://github.com/bereket-09/telegram-ussd-delight): a USSD simulator that runs USSD menus as a Telegram Mini App.

## License

MIT (as declared in `package.json`).
