# Question 19: What is the difference between authentication and authorization, and how do you implement them in a Node.js API?

**Difficulty:** Intermediate

---

## Answer

- **Authentication (AuthN)** answers **"Who are you?"** — verifying identity with credentials (password, token, API key, OAuth login, passkey).
  - Failure → **401 Unauthorized** ("we don't know who you are").
- **Authorization (AuthZ)** answers **"What are you allowed to do?"** — checking permissions for a specific action on a specific resource.
  - Failure → **403 Forbidden** ("we know who you are, but you can't do this").
  - Sometimes **404** is returned instead of 403 to avoid revealing that a resource exists.

Authentication always comes **first**; authorization depends on knowing the user.

### Common authentication methods

| Method | How it works | Typical use |
| --- | --- | --- |
| **Session + cookie** | Server stores session (Redis/DB); browser sends session ID cookie | Traditional web apps, same-domain SPAs |
| **JWT (Bearer token)** | Signed token containing claims; server verifies signature | APIs, mobile apps, microservices |
| **API keys** | Static secret per client | Server-to-server, public APIs |
| **OAuth 2.0 / OpenID Connect** | Delegate login to an identity provider (Google, Auth0, Okta, Keycloak) | "Login with Google", enterprise SSO |
| **Passkeys / WebAuthn** | Public-key cryptography on the user's device | Modern passwordless login |

### Common authorization models

| Model | Description | Example |
| --- | --- | --- |
| **RBAC** (Role-Based) | Permissions attached to roles; users have roles | `admin`, `editor`, `viewer` |
| **Permission-based** | Fine-grained permissions (`orders:refund`) assigned to roles/users | Admin dashboards |
| **ABAC** (Attribute-Based) | Rules based on attributes of user, resource, environment | "Managers can approve expenses < $5,000 in their department" |
| **Ownership / ReBAC** | Access based on relationships to the resource | "Users can edit their own posts"; Google Docs sharing |

---

## How it works

```mermaid
flowchart LR
    A["Request with credentials<br/>(cookie / Bearer token)"] --> B{"Authentication<br/>valid identity?"}
    B -->|no| C["401 Unauthorized"]
    B -->|yes| D["req.user = { id, roles }"]
    D --> E{"Authorization<br/>role / permission check"}
    E -->|no| F["403 Forbidden"]
    E -->|yes| G{"Resource-level check<br/>owner or permitted?"}
    G -->|no| F
    G -->|yes| H["Execute handler"]
```

**How to read it:** authentication runs once per request and attaches the user. Authorization happens in two layers: **route-level** (does the role allow this action at all?) and **resource-level** (does this user have access to *this particular* record?). Skipping the resource-level check causes **IDOR** vulnerabilities.

---

## Code Example

```javascript
// auth.js
import jwt from 'jsonwebtoken';

const ROLE_PERMISSIONS = {
  customer: ['orders:read:own', 'orders:create'],
  support: ['orders:read:any', 'orders:refund'],
  admin: ['orders:read:any', 'orders:refund', 'orders:delete', 'users:manage'],
};

class HttpError extends Error {
  constructor(status, message) {
    super(message);
    this.status = status;
  }
}

// AUTHENTICATION: who are you?
export function authenticate(req, res, next) {
  const header = req.get('authorization');
  if (!header?.startsWith('Bearer ')) return next(new HttpError(401, 'Missing bearer token'));

  try {
    const payload = jwt.verify(header.slice(7), process.env.JWT_SECRET, {
      algorithms: ['HS256'],
      issuer: 'orders-api',
    });
    req.user = { id: payload.sub, role: payload.role };
    next();
  } catch {
    next(new HttpError(401, 'Invalid or expired token'));
  }
}

// AUTHORIZATION (route level): may this role perform this action at all?
export function requirePermission(...needed) {
  return (req, res, next) => {
    const granted = ROLE_PERMISSIONS[req.user?.role] ?? [];
    const ok = needed.some((permission) => granted.includes(permission));
    if (!ok) return next(new HttpError(403, 'Insufficient permissions'));
    next();
  };
}

// AUTHORIZATION (resource level): may this user access THIS order?
export function canReadOrder(user, order) {
  const granted = ROLE_PERMISSIONS[user.role] ?? [];
  if (granted.includes('orders:read:any')) return true;
  return granted.includes('orders:read:own') && order.customerId === user.id;
}
```

```javascript
// routes.js
import express from 'express';
import { authenticate, requirePermission, canReadOrder } from './auth.js';

const router = express.Router();
router.use(authenticate); // every route below requires a valid identity

router.get('/orders/:id', requirePermission('orders:read:own', 'orders:read:any'), async (req, res) => {
  const order = await orderRepository.findById(req.params.id);

  // Return 404 for both "missing" and "not yours" to avoid leaking existence
  if (!order || !canReadOrder(req.user, order)) {
    return res.status(404).json({ error: 'Order not found' });
  }
  res.json(order);
});

router.post('/orders/:id/refund', requirePermission('orders:refund'), async (req, res) => {
  const refund = await refundService.refund(req.params.id, { by: req.user.id });
  res.status(201).json(refund);
});

// Even better for lists: filter in the query itself
router.get('/orders', async (req, res) => {
  const filter = req.user.role === 'customer' ? { customerId: req.user.id } : {};
  res.json(await orderRepository.find(filter));
});

export default router;
```

## Code Explanation

- **`authenticate`** verifies the JWT signature, pins the algorithm to `HS256` (prevents algorithm-confusion attacks), checks the issuer, and attaches a minimal `req.user`. Any failure → 401.
- **`requirePermission`** is a middleware factory checking role permissions. We check **permissions**, not role names, in routes — so adding a new role doesn't require changing every route.
- **`canReadOrder`** is the **resource-level** check. Without it, a customer could read any order by changing the ID in the URL (IDOR).
- Returning **404** instead of 403 for "not yours" avoids confirming that order IDs exist.
- For lists, authorization is applied **in the database query** so users never receive other users' data, and pagination counts stay correct.

---

## Real-World Example

Many data breaches are **broken object-level authorization** (OWASP API Security #1): `GET /api/invoices/10432` returned any invoice because the API only checked that the user was logged in. Policy libraries like **CASL**, **Casbin**, or services like **OpenFGA/Oso** help centralize these rules in larger systems.

---

## Interview Tip

- Give the crisp distinction: **AuthN = identity (401), AuthZ = permissions (403)**.
- Mention **RBAC vs ABAC vs ownership**, and stress **resource-level checks (IDOR prevention)**.
- Show that authorization belongs in **middleware and in the service/query layer**, not just the frontend (hiding a button is not security).
