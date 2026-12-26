# AI-Powered Phygital Dining

A restaurant service prototype built for an Oulu University of Applied Sciences bachelor’s thesis. Guests scan a table QR code to browse the menu, prepare an order, ask the AI assistant a question, or request staff help without creating an account.

[Open the demo hub](https://thesis2026-restaurant-customer-serv.vercel.app/) · [Run locally](#run-locally)

## See it in action

### Browse the menu and review an order

![Mobile TestPizza menu next to a table order draft awaiting customer confirmation](guest-menu-and-order-draft.webp)

The guest builds a draft from the restaurant’s menu and reviews its items and total before confirming. Source: thesis Figure 7, captured from the running, database-backed build.

### Hand a request to staff

![Guest chat beside the staff request queue showing an allergy handover for the same table](guest-allergy-handover.webp)

The guest reports an allergy in chat. The assistant directs the guest to staff, and the staff queue receives a request for the same table. Source: thesis Figure 14, captured from the running build.

The [demo hub](https://thesis2026-restaurant-customer-serv.vercel.app/) lists seeded tables and staff routes. The hosted guest flow currently reports that customer sessions are unavailable. Use the local seeded instance to try the full guest flow. Staff and administrator screens require sign-in.

## Architecture

```mermaid
flowchart LR
    Q["Table QR code"] --> G["Guest web app"]
    S["Staff workspace"] <--> A["Next.js application API"]
    G <--> A
    A <--> P["PostgreSQL and Prisma"]
    A --> R["Published knowledge retrieval"]
    R --> V["pgvector"]
    A <--> M["Gemini"]
    V --- P
```

- **Guest sessions** connect each table’s menu, order drafts, chat, and service requests.
- **Staff tools** surface requests and orders, manage tables and menus, and support handovers.
- **AI administration** manages versioned instructions and published restaurant knowledge. Response traces let staff review retrieved evidence and handover decisions.
- **Data integrity** relies on restaurant-scoped queries, database constraints, and transactional order and session updates.

## Run locally

```bash
git clone https://github.com/duc-thanh-danh-do/thesis2026-restaurant-customer-service.git
cd thesis2026-restaurant-customer-service
npm ci
```

Copy [`.env.example`](https://github.com/duc-thanh-danh-do/thesis2026-restaurant-customer-service/blob/main/.env.example) to `.env`. Set `DATABASE_URL` to a development PostgreSQL database with pgvector available. Set `GEMINI_API_KEY` for live AI responses.

```bash
npx prisma migrate dev
npx prisma generate
npx tsx prisma/seed.ts
npm run dev
```

Open [the seeded table route](http://localhost:3000/table/testpizza-table-1) or [the demo hub](http://localhost:3000).

## Verification

```bash
npm test
npm run typecheck
npm run lint
npm run test:e2e
```

The thesis reports 96 passing Node.js tests for its reviewed snapshot. For the current implementation and test prerequisites, see the [repository’s test strategy](https://github.com/duc-thanh-danh-do/thesis2026-restaurant-customer-service/blob/main/docs/test-strategy-implementation.md).

## Thesis

*AI-Powered Phygital Dining: An Account-Free Web Ordering and Service Communication System*. Danh Do, Thach Nguyen, and Xuan Zhao. Bachelor’s thesis, Oulu University of Applied Sciences, 2026.
