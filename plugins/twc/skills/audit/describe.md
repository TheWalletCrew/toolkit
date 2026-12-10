# Writing Describe()

## The model

- A pass template (`server/passes/{name}.yml`) declares
  `dataProviders: [{ provider: cegid.y2.loyalty }, { provider: script, scriptId: crm }]`.
- A provider writes variables the template reads with Liquid: `{group}.{key}` for a platform
  provider (`cegid.y2.points`), `custom.{scriptId}.…` or the script's namespace for a script,
  and identifiers as `id.{key}`.
- Two kinds of script feed templates, both through a `Describe()` method:
  - a **pass data provider script**: registers `runtime.scriptable.passDataProvider.{scriptId}`
    (legacy: `runtime.scriptable.customerProvider.{scriptId}`) and is declared in a template as
    `{ provider: script, scriptId }`;
  - an extension's **custom mapping** script: extends the extension's standard mapping and
    writes extra variables on the account (table below).

JavaScript sees the C# method names unchanged: `Describe`, `Fill`, `MapFromShopify` — PascalCase.

## Write Describe()

`Describe()` declares what the script writes, so the admin lists the variables before any
pass holds them, the variable picker offers them, and the template warnings disappear.

### Custom mapping of an extension

File names: follow rule SCRIPT-12 (e.g. `y2.mapping.js`); the
file column below is the admin Scripts-tab name, for reference.

| Endpoint (`register(…)` name)           | Admin tab file                                | `Describe()` covers                                   |
| --------------------------------------- | --------------------------------------------- | ----------------------------------------------------- |
| `extensions.actito.profile.mapper`      | `server/scripts/actito.profile.mapper.js`     | `MapFromActitoProfiles`                               |
| `extensions.aparte.ticket.mapper`       | `server/scripts/aparte.ticket.mapper.js`      | `MapFromAparte`                                       |
| `extensions.bloomreach.customer.mapper` | `server/scripts/bloomreach.customer.mapper.js` | `MapFromBloomreach`                                  |
| `extensions.cegid.ur.mapper`            | `server/scripts/cegid.ur.mapper.js`           | `MapFromUR`                                           |
| `extensions.cegid.y2.mapper`            | `server/scripts/cegid.y2.mapper.js`           | `MapFromY2`                                           |
| `extensions.comarch.customerMapper`     | `server/scripts/comarch.customerMapper.js`    | `MapFromComarch` and `MapTransactionBalanceFromComarch` |
| `extensions.comarch.locationMapper`     | `server/scripts/comarch.locationMapper.js`    | `MapFromComarch`                                      |
| `extensions.secutix.contact.mapper`     | `server/scripts/secutix.contact.mapper.js`    | `MapToNeostore`                                       |
| `extensions.secutix.movement.mapper`    | `server/scripts/secutix.movement.mapper.js`   | `MapFromSecutix`                                      |
| `extensions.shopify.customerMapper`     | `server/scripts/shopify.customerMapper.js`    | `MapFromShopify`                                      |

Only `fields` is read for a mapping; `namespace` and `identifiers` are ignored. Templates read them under the
extension's namespaced name, as the admin's variable picker shows it.

```js
export default function (context) {
  context.register("extensions.shopify.customerMapper", {
    MapFromShopify(data, account) {
      account["tier"] = /* … from data … */;
      account["ordersCount"] = /* … from data … */;
    },
    MapToShopify(account, data) {},
    Describe() {
      return {
        fields: [
          { path: "tier", type: "string", description: "Loyalty tier" },
          { path: "ordersCount", type: "number", description: "Orders placed on Shopify" },
        ],
      };
    },
  });
}
```

### Pass data provider script

```js
Describe() {
  return {
    namespace: "crm",                          // optional; the script id when omitted
    identifiers: [{ key: "customerId" }],      // pass identifiers read, without "id."
                                               // optional: true | requiresSignature: true
    fields: [                                  // every variable Fill() writes
      { path: "loyaltyPoints", type: "number", description: "Current balance" },
      { path: "storeId", role: "storeId" },    // role: what the value means to the platform
    ],
  };
}
```

The namespace must not be a platform group and must not be shared by two scripts.

### Rules for both

- `type`: `string` (default), `number`, `boolean`, `datetime`, `object`, `array`.
- Derive `fields` by reading the map/fill method(s) listed above: every key they set, with its
  real type, a `description` a template author understands. Nested writes
  (`account["crm"]["points"]`) become a dotted `path` (`crm.points`).
- Never declare a field the method does not write; a branch that writes it only sometimes is
  still declared.
- Match the registration style the tenant's other scripts use. `Describe()` is optional: a
  script without it keeps working, its variables are just undeclared.
