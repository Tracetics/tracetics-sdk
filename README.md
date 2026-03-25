# tracetics-sdk

Official TypeScript SDK for [Tracetics](https://tracetics.com) — funnel analytics for developers.

## Installation

```bash
npm install tracetics-sdk
```

## Quick Start

```typescript
import { Tracetics } from 'tracetics-sdk';

const tracetics = new Tracetics({
  tenantKey: 'YOUR_TENANT_KEY',
  trackedAppKey: 'YOUR_APP_KEY',
});

await tracetics.track('signup_completed', 'user-123');
```

## Usage

### Track an event

```typescript
await tracetics.track('purchase_completed', 'user-123');
```

### Track with metadata

```typescript
await tracetics.track('purchase_completed', 'user-123', {
  plan: 'pro',
  amount: 59.90,
});
```

## API Reference

| Parameter       | Type | Description |
|-----------------|------|-------------|
| `tenantKey`     | `string` | Your Tracetics Tenant Key |
| `trackedAppKey` | `string` | Your Tracked App Key |
| `endpoint`      | `string` | Custom endpoint (optional) |

## Documentation

Full documentation at [tracetics.com/docs](https://tracetics.com/docs)

## npm

[npmjs.com/package/tracetics-sdk](https://www.npmjs.com/package/tracetics-sdk)

## License

MIT
