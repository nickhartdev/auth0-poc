# Auth0 Multi-App Organization POC

Validates that a single Auth0 Organization works across multiple applications running on different origins.

## Setup

### 1. Auth0 Dashboard Configuration

**Create Organization:**
- Go to Organizations → Create Organization
- Name: `poc-multi-app-org`
- Enable connections: At minimum, enable "Username-Password-Authentication"
- (Optional) Add verified domain for domain-based discovery

**Create Two SPA Applications:**

| Setting | App 1 (Transform) | App 2 (Catalog) |
|---------|-------------------|-----------------|
| Name | `poc-transform-spa` | `poc-catalog-spa` |
| Application Type | Single Page Application | Single Page Application |
| Allowed Callback URLs | `http://localhost:3000/app1.html` | `http://localhost:3001/app2.html` |
| Allowed Logout URLs | `http://localhost:3000/app1.html` | `http://localhost:3001/app2.html` |
| Allowed Web Origins | `http://localhost:3000` | `http://localhost:3001` |

**Configure Organization Settings (per app):**
- Go to Application → Settings → Organizations
- Type of Users: "Business Users"
- Login Flow: "Prompt for Organization" or "Allow Organization Discovery"

**Add Test User:**
- Create a user in Authentication → Database → Username-Password-Authentication
- Go to Organization → Members → Add Members
- Add the test user to the organization

### 2. Run Both Test Apps

Open two terminals:

```bash
# Terminal 1 - App 1 (Transform) on port 3000
python3 -m http.server 3000
```

```bash
# Terminal 2 - App 2 (Catalog) on port 3001
python3 -m http.server 3001
```

Open both:
- App 1: http://localhost:3000/app1.html
- App 2: http://localhost:3001/app2.html

### 3. Validation Steps

1. In App 1: Enter domain, client ID, click "Save Config" → "Initialize" → "Login"
2. Note the `org_id`, `aud`, and `sub` values
3. In App 2: Enter domain, client ID for App 2, click "Save Config" → "Initialize" → "Login"
4. Compare values between the two tabs

### Expected Results

| Claim | Expected |
|-------|----------|
| `org_id` | **Same** across both apps (if both use Organizations) |
| `aud` (client_id) | **Different** (each app's client ID) |
| `sub` (user_id) | **Same** across both apps |

If `org_id` and `sub` match while `aud` differs, the POC validates that:
- A single organization can serve multiple applications
- User identity is consistent across applications
- Each app issues tokens with its own client_id
- Different origins work correctly

## Files

- `app1.html` - App 1 (Transform) test page, runs on port 3000
- `app2.html` - App 2 (Catalog) test page, runs on port 3001
- `multi-app-org-test.html` - Single-page version (both apps in one page)
- `README.md` - This file
