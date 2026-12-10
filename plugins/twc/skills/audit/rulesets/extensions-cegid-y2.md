---
name: extensions-cegid-y2
applies: the Cegid Y2 extension is enabled
group: scripts
files: config.yml, server/y2.yml, server/flows.yml, server/data/stores.yml, server/scripts/
calls: twc_tenants_get
---

# Ruleset: Cegid Y2 Extensions

> Verifies that the Cegid Y2 extension has a complete, internally consistent configuration and that its scripts use supported Y2 extension points safely.

## Rules

| ID | Name | Description | How to verify | Type |
|----|------|-------------|---------------|------|
| Y2-1 | Cegid Y2 is enabled and configured | The `cegid.y2` extension and `server/y2.yml` must both exist. | Use `twc_tenants_get` and confirm `cegid.y2` is enabled. Use `twc_config_files_get` for `server/y2.yml`; mark `FAILED` if the file is missing, empty, or invalid YAML. In remarks, state whether the extension and file were found. Never include credential values. | automated |
| Y2-2 | Y2 connections are structurally valid | Every Y2 connection must be complete, unambiguous, and suitable for the selected environment. | Parse `server/y2.yml`. Require a non-empty `connections` list; unique, non-empty `name` values with no leading or trailing whitespace; exactly one `isDefault: true`; and non-empty `serviceUrl`, `databaseId`, `userName`, and `password` values for every connection. Require each `serviceUrl` to be an absolute HTTP(S) URL. Mark `FAILED` for any structural violation. Mark `WARNING` for placeholder credentials or values inconsistent with the selected environment. Do not test, print, or compare secret values. In remarks, list connection names, identify the default, and summarize any structural or environment concerns. | automated |
| Y2-3 | Multi-connection stores are consistent | When more than one Y2 connection is configured, each connection name represents a store and must resolve to a store with the same `storeId`. | If `server/y2.yml` contains more than one connection, use `twc_config_files_get` for `server/data/stores.yml`. Require the file and a non-empty `stores` list. Compare every `connections[].name` to `stores[].storeId` as an exact string, preserving leading zeros and rejecting whitespace differences. Mark `FAILED` for missing, duplicate, or ambiguous matches. If there is only one connection, mark this rule `INFORMATIONAL`. In remarks, list the connection-to-store matches and every unmatched connection or duplicate store ID. | automated |
| Y2-4 | Y2 customer providers are configured | `server/flows.yml` must expose at least one active Cegid Y2 customer provider. | Use `twc_config_files_get` for `server/flows.yml` and parse `customerProviders`. Collect active provider entries whose `type` is `y2` or starts with `y2.`; ignore commented examples. Mark `FAILED` if the file, list, or all Y2 providers are missing. In remarks, list every active Y2-related provider type exactly as configured. | automated |
| Y2-5 | Y2 customer writes are connected to flows | A direct Y2 tenant must have at least one active registration flow that writes customer data through a `y2Customer` step. | Parse active `flows` entries in `server/flows.yml`; ignore commented steps. Require at least one flow containing `steps[].type: y2Customer`. For each such flow, verify that the step occurs before steps that depend on the Y2 customer, such as `y2Loyalty`, pass creation using Y2 identifiers, or `livestore`. Mark `FAILED` if no qualifying flow exists or a dependent step precedes `y2Customer`. In remarks, list every flow containing `y2Customer` and its step order. | automated |
| Y2-6 | Y2 scripts use valid extension contracts | Every script registering a Cegid Y2 endpoint must use a supported endpoint and implementation contract. | Use `twc_config_files_get` with `server/scripts/*`. Treat a script as Y2-related when its path starts with `server/scripts/y2`, it registers an `extensions.cegid.y2.*` endpoint, or it reads/writes Y2 identifiers or Y2-specific data. Validate JavaScript syntax and every Y2 registration against the contracts below. Require referenced functions to exist and use exact case-sensitive endpoint and method names. Mark `FAILED` for unsupported endpoints, missing methods, invalid return shapes, wrong mutation direction, or code that can clearly throw for optional Y2 data. In remarks, summarize each Y2-related script separately: path, all registered endpoints, implemented methods, business mapping/filter/interception performed, and any defect or risk found. If no Y2 scripts exist, mark this rule `INFORMATIONAL`. | automated |
| Y2-7 | Y2 scripts preserve data and operational safety | Custom Y2 logic must not corrupt standard mappings, leak customer data, or perform unrelated side effects. | For every script found by Y2-6, verify that optional objects and arrays are initialized or null-guarded before access; existing `UserDefined*` values are preserved unless replacement is intentional; updates do not introduce duplicate IDs or null array entries; single-item lookup uses logic that actually returns one item; mapper functions do not mutate their source argument; and scripts do not log raw customer/SOAP payloads, embed secrets, make unrelated network calls, or register unrelated runtime endpoints without a clear reason. Mark `FAILED` for unsafe behavior and `WARNING` for suspicious but potentially intentional overrides. Treat overrides as valid only when their purpose is evident and internally consistent. In remarks, list each material mutation or override and explain why it is safe, suspicious, or invalid. | automated |
| Y2-8 | Receipt settings are internally consistent | Connection-level and optional store-level Y2 receipt settings must be valid and intentional. | Parse each connection's optional `receiptSettings`. When present, require `templateId` to be a string and `duplicate` to be a boolean. Parse optional `stores[].y2.receiptTemplateId` values in `server/data/stores.yml`; require non-empty strings and ensure each override belongs to a valid store. Mark `FAILED` for malformed settings or overrides belonging to an invalid store. A store override may differ from the connection default; mark `WARNING` and report differing values for human confirmation. In remarks, list connection-level template IDs, duplicate settings, store overrides, and any conflicting or malformed values. | automated |
| Y2-9 | Language mapping is complete and deliberate | When a mapper writes Y2 `LanguageId`, every tenant language must have a valid mapping or an explicit fallback. | For Y2 mapper scripts that assign `data.LanguageId`, use `twc_config_files_get` for `config.yml` and collect the tenant's configured languages. Verify each language resolves to a non-empty Y2 language code and that unknown or missing locales have deliberate fallback behavior. Accept a fixed `LanguageId` for a genuinely single-language tenant. Mark `FAILED` for empty-string fallbacks or configured languages with no mapping. Mark `WARNING` for inconsistent casing comparisons or unreachable mappings. In remarks, list the locale-to-Y2 mappings and fallback behavior. If no script customizes `LanguageId`, mark this rule `INFORMATIONAL`. | automated |

## Common patterns

- Direct Y2 tenants use `server/y2.yml` with a `connections` list and one default connection.
- Customer synchronization is exposed through active `y2` customer providers and `y2Customer` flow steps.
- Optional Y2 capabilities are represented by `y2.*` customer provider types and must be reported exactly as configured.
- Multi-connection configurations use connection names as store identifiers; identifiers are strings and may contain leading zeros or regional prefixes.
- Custom mapping commonly extends `UserDefinedData`, `UserDefinedBooleans`, `UserDefinedTexts`, language data, consent data, or advisor projection without replacing unrelated built-in values.
- Receipt templates may have a connection default and store-specific overrides; differences require explicit reporting rather than silent normalization.
- Y2-related behavior is not reliably identified by filename alone, so both script contents and registrations must be inspected.

## Remarks requirements

- Use concrete evidence: file paths, connection names, store IDs, provider types, endpoint names, and method names.
- Summarize all Y2-related scripts identified by Y2-6, including scripts that combine a Y2 endpoint with another runtime endpoint. Describe each registered endpoint separately.
- Do not include passwords, secret values, raw customer records, SOAP payloads, or other sensitive configuration values.
- Distinguish mandatory failures from suspicious but potentially intentional behavior. Use `FAILED` for violated contracts or missing required configuration and `WARNING` for behavior that needs human confirmation.

## Script contract reference

Scripts placed in `/server/scripts/` are aggregated and loaded at runtime. Each script file exports a default function that receives a `context` object and calls `context.register(endpointName, implementation)` to wire up extension logic.

## How to register an endpoint

```js
export default function(context) {
  context.register('extensions.cegid.y2.mapper', {
    MapToY2: mapToY2,
    MapFromY2: mapFromY2,
  });
};
```

---

## Available extension points

| Endpoint name | Interface | Purpose |
|---|---|---|
| `extensions.cegid.y2.mapper` | `IScriptableMapper` | Override / augment customer field mapping |
| `extensions.cegid.y2.advisorRepository` | `IScriptableAdvisorRepository` | Filter and project store advisors |
| `extensions.cegid.y2.connectionInterceptor` | `IScriptableY2ConnectionInterceptor` | Intercept raw SOAP requests / responses |

All three are optional. The runtime checks whether a registration exists before calling any function, so unregistered endpoints fall back to the built-in behaviour.

---

## `extensions.cegid.y2.mapper`

**Interface:** `IScriptableMapper`  
**Goal:** Enrich the standard Y2 ↔ platform customer mapping in both directions. All standard field translations are already applied before the script is invoked; the script only needs to handle fields that the built-in mapping does not cover (e.g. `UserDefinedTexts`, `UserDefinedBooleans`, brand-specific fields).

### `MapFromY2(data, account)`

Called when a customer record has been **read from Y2** and is being translated into a platform `AccountEntity`.

| Parameter | Type | Direction | Description |
|---|---|---|---|
| `data` | `CustomerQueryData` | read | Full Y2 customer record as returned by the Y2 SOAP API. Standard fields (`email`, `phone`, `firstName`, `lastName`, `sex`, `title`, `consents_*`, `storeId`, `advisor`) are already mapped onto `account`. |
| `account` | `AccountEntity` | read/write | Platform customer dictionary. Mutate it to add or override properties. |

**When it is invoked:** immediately after the built-in `FillAccountEntity` logic, during both customer lookup (`Y2CustomerProvider`) and profile refresh (`Y2CustomerFlowElement`).

**Return value:** `void` — mutate `account` in place.

#### `data` — `CustomerQueryData` contract

`CustomerQueryData` extends `CustomerData` which extends `CustomerDataBase`. All properties are available on `data`.

**`CustomerDataBase` properties (shared base)**

| Property | Type | Description |
|---|---|---|
| `FirstName` | `string` | Customer first name |
| `LastName` | `string` | Customer last name |
| `AlternateFirstName` | `string` | Alternate first name (localised) |
| `AlternateLastName` | `string` | Alternate last name (localised) |
| `TitleId` | `string` | Civility / title code (e.g. `"MR"`, `"MRS"`) |
| `EmailData` | `EmailDataType` | Email address + preferences |
| `PhoneData` | `PhoneDataType` | Phone numbers (cellular, home, office) |
| `AddressData` | `AddressDataType` | Postal address |
| `SalesPersonId` | `string` | Primary advisor ID |
| `SalesPerson2Id` | `string` | Secondary advisor ID |
| `SalesPerson3Id` | `string` | Tertiary advisor ID |
| `UsualStoreId` | `string` | Customer's usual store |
| `IsCompany` | `bool?` | Whether the account represents a company |
| `ActivitySectorCode` | `string` | Activity sector code |
| `BusinessAreaCode` | `string` | Business area code |
| `OriginCode` | `string` | Customer origin code |
| `PriceListCode` | `string` | Assigned price list |
| `RiskLevel` | `string` | Credit/risk level |
| `CpfCnpjCode` | `string` | Brazilian tax identifier |
| `MunicipalRegistration` | `string` | Municipal registration (Brazil) |
| `RegionalRegistration` | `string` | Regional registration (Brazil) |
| `UserDefinedBooleans` | `UserDefinedBoolean[]` | Custom boolean fields defined in Y2 |
| `UserDefinedDates` | `UserDefinedDate[]` | Custom date fields |
| `UserDefinedTexts` | `UserDefinedText[]` | Custom text fields |
| `UserDefinedValues` | `UserDefinedValue[]` | Custom numeric/decimal fields |
| `UserDefinedData` | `UserDefinedDataType` | Additional structured user-defined data |
| `LastModificationDate` | `DateTime?` | Last modification timestamp |

**`CustomerData` additional properties**

| Property | Type | Description |
|---|---|---|
| `Barcode` | `string` | Loyalty card barcode |
| `Sex` | `string` | Gender code (`"M"`, `"F"`, etc.) |
| `BirthDateData` | `BirthDateDataType` | Birth date (day, month, year) |
| `LanguageId` | `string` | Preferred language |
| `NationalityId` | `string` | Nationality code |
| `ActivityCode` | `string` | Customer activity code |
| `FiscalId` | `string` | Fiscal/tax identifier |
| `ItalianFiscalId` | `string` | Italian Codice Fiscale |
| `PassportNumber` | `string` | Passport number |
| `ShortName` | `string` | Short/nickname |
| `LongDescription` | `string` | Free-text description |
| `CompanyIdNumber` | `string` | Company registration number |
| `CompanyTitleId` | `string` | Company title code |
| `CurrencyId` | `string` | Default currency |
| `VATSystem` | `string` | VAT system code |
| `DirectMail` | `bool?` | Direct mail opt-in flag |
| `OptinEmail` | `CustomerInformationType?` | Email marketing opt-in (`BrandOnly` \| `DoNotUse`) |
| `OptinMobile` | `CustomerInformationType?` | SMS marketing opt-in |
| `OptinPostal` | `CustomerInformationType?` | Postal marketing opt-in |
| `OptinHomePhone` | `CustomerInformationType?` | Home phone opt-in |
| `OptinOfficePhone` | `CustomerInformationType?` | Office phone opt-in |
| `OptinAlternativeEmail` | `CustomerInformationType?` | Alternative email opt-in |
| `ValidEmail` | `bool?` | Whether the email address is verified |
| `ValidMobile` | `bool?` | Whether the mobile number is verified |
| `ValidHomePhone` | `bool?` | Whether home phone is verified |
| `ValidOfficePhone` | `bool?` | Whether office phone is verified |
| `ValidAlternativeEmail` | `bool?` | Whether alternative email is verified |
| `UserFields` | `UserField[]` | Legacy user-defined fields |

**`CustomerQueryData` additional properties (read-only, only present when reading)**

| Property | Type | Description |
|---|---|---|
| `CustomerId` | `string` | Y2 internal customer ID |
| `CreationStoreId` | `string` | Store where the customer was created |
| `Closed` | `bool` | Whether the account is closed |
| `IsProspect` | `bool` | Whether the account is a prospect (not yet a full customer) |
| `IsVirtual` | `bool?` | Whether this is a virtual/anonymous account |
| `LastDateUpdate` | `DateTime?` | Last update timestamp |
| `Notepad` | `string` | Internal notes |
| `InvoiceCustomerId` | `string` | ID of the invoice customer if different |

#### `account` — `AccountEntity` contract

`AccountEntity` is a string-keyed dictionary (`IDictionary<string, object>`). The following keys are populated by the standard mapping before the script is called:

| Key | Type | Description |
|---|---|---|
| `email` | `string` | Primary email address |
| `phoneNumber` | `string` | Mobile phone number |
| `firstName` | `string` | First name |
| `lastName` | `string` | Last name |
| `sex` | `string` | Gender code |
| `title` | `string` | Civility / title code |
| `advisor` | `string` | Primary advisor ID |
| `storeId` | `string` | Usual store ID |
| `consents_email` | `bool` | Email marketing consent |
| `consents_emailReceipt` | `bool` | Email receipt consent |
| `consents_post` | `bool` | Postal consent |
| `consents_sms` | `bool` | SMS consent |
| `birthDate-day` | `int` | Birth day |
| `birthDate-month` | `int` | Birth month |
| `birthDate-year` | `int` | Birth year |
| `isProspect` | `bool` | Prospect flag |
| `debug.y2.customer` | `CustomerQueryData` | Full raw Y2 record (for debugging only) |

The script can **add new keys** or **override existing ones**. Use string indexer syntax:

```js
function mapFromY2(data, account) {
  // Map a Y2 user-defined text field to a platform property
  const loyaltyTier = data.UserDefinedTexts?.find(t => t.Id === 'LOYALTY_TIER');
  if (loyaltyTier) {
    account['loyalty_tier'] = loyaltyTier.Value;
  }
}
```

---

### `MapToY2(account, data)`

Called when a customer record is being **written to Y2** (create or update), after the built-in mapping has already populated `data`.

| Parameter | Type | Direction | Description |
|---|---|---|---|
| `account` | `AccountEntity` | read | Platform customer data. Contains all properties set during the current operation. |
| `data` | `CustomerInputData` | read/write | Y2 SOAP payload about to be sent. Standard fields are already populated; mutate to add extra Y2 fields. |

**When it is invoked:** at the end of `BuildCustomerData` inside `Y2CustomerFlowElement`, just before the data is submitted to Y2.

**Return value:** `void` — mutate `data` in place.

#### `data` — `CustomerInputData` contract

`CustomerInputData` shares all `CustomerDataBase` and `CustomerData` properties listed above (it extends `CustomerData`), plus:

| Property | Type | Description |
|---|---|---|
| `Closed` | `bool?` | Set to `true` to close/deactivate the account |
| `IsProspect` | `bool?` | Set the prospect flag |
| `InvoiceCustomerId` | `string` | Invoice customer override |
| `Notepad` | `string` | Internal notes |

> **Important:** After the script returns, the runtime automatically strips any `null` entries from `UserDefinedBooleans`, `UserDefinedDates`, `UserDefinedTexts`, `UserDefinedValues`, and `UserFields` because Y2 rejects arrays that contain null elements. Do not add null values to those arrays.

```js
function mapToY2(account, data) {
  // Write a platform custom property back into a Y2 user-defined text field
  const loyaltyTier = account['loyalty_tier'];
  if (loyaltyTier) {
    data.UserDefinedTexts = [
      ...(data.UserDefinedTexts ?? []),
      { Id: 'LOYALTY_TIER', Value: loyaltyTier },
    ];
  }
}
```

---

## `extensions.cegid.y2.advisorRepository`

**Interface:** `IScriptableAdvisorRepository`  
**Goal:** Control which Y2 salespersons appear as store advisors in platform, and how they are presented.

The runtime pre-filters the Y2 advisor list by:
1. `DeletionDate > now` (not deleted)
2. Contract period active (`Contract.Period.StartDate < now < Contract.Period.EndDate`), if a contract is set
3. `StoreId == requestedStoreId` OR `Detail.StoresIds.Contains(requestedStoreId)`

The script then applies additional filtering (`Filter`) and projection (`Project`).

### `Filter(advisor)`

Called for **each pre-filtered Y2 advisor**. Return `true` to include the advisor, `false` to exclude.

| Parameter | Type | Description |
|---|---|---|
| `advisor` | `Salesperson` | Y2 advisor record |

**Return value:** `boolean`

### `Project(advisor)`

Called for each advisor that passed `Filter`. Transforms the Y2 `Salesperson` into the platform `Advisor` object returned by the API. If this endpoint is not registered, the default projection is used: `{ AdvisorId: advisor.Id, DisplayName: "{FirstName} {LastName}" }`.

| Parameter | Type | Description |
|---|---|---|
| `advisor` | `Salesperson` | Y2 advisor record |

**Return value:** `Advisor` — `{ AdvisorId: string, DisplayName: string }`

#### `Salesperson` contract

| Property | Type | Description |
|---|---|---|
| `Id` | `string` | Y2 unique salesperson identifier |
| `FirstName` | `string` | First name |
| `LastName` | `string` | Last name |
| `StoreId` | `string` | Primary store assignment |
| `DeletionDate` | `DateTime` | Deletion date (if in the past, the record is logically deleted) |
| `Detail` | `SalespersonDetail` | Detailed data including `Contract` (with `Period.StartDate`, `Period.EndDate`) and `StoresIds` (list of additional store IDs) |
| `Communication` | `SalespersonCommunication` | Contact information |
| `Roles` | `RoleType[]` | Y2 role codes assigned to this salesperson |
| `SystemFields` | `SalespersonSystemFields` | System-managed metadata |
| `UserDefined` | `SalespersonUserDefined` | User-defined fields |

#### `Advisor` contract (return type of `Project`)

| Property | Type | Description |
|---|---|---|
| `AdvisorId` | `string` | Identifier exposed to the platform API (typically `Salesperson.Id`) |
| `DisplayName` | `string` | Human-readable name shown in the UI |

```js
export default function(context) {
  context.register('extensions.cegid.y2.advisorRepository', {
    Filter: filter,
    Project: project,
  });
};

function filter(advisor) {
  // Only include advisors with a specific role
  return advisor.Roles?.some(r => r.Id === 'STORE_STAFF') ?? false;
}

function project(advisor) {
  return {
    AdvisorId: advisor.Id,
    DisplayName: `${advisor.FirstName} ${advisor.LastName} (${advisor.StoreId})`,
  };
}
```

---

## `extensions.cegid.y2.connectionInterceptor`

**Interface:** `IScriptableY2ConnectionInterceptor` (extends `IScriptableSoapRequestInterceptor`)  
**Goal:** Intercept every SOAP HTTP request to and response from the Y2 API. Useful when a partner exposes a modified Y2 endpoint (different URL, extra headers, custom authentication) or when raw traffic needs to be logged.

### `OnBeforeRequest(url, headers, content)`

Called **before each HTTP request** is sent to Y2.

| Parameter | Type | Description |
|---|---|---|
| `url` | `string` | Target URL of the SOAP request |
| `headers` | `object` (`Dictionary<string, string>`) | HTTP request headers |
| `content` | `string` | Raw SOAP XML body (UTF-8 string) |

**Return value:** `HttpRequestMessage` — `{ Url: string, Headers: object, Content: string }`  
Return a (possibly modified) request object. You must return all three fields even if unchanged.

### `OnAfterRequest(soapAction, content)`

Called **after each HTTP response** is received from Y2.

| Parameter | Type | Description |
|---|---|---|
| `soapAction` | `string \| null` | Value of the `SOAPAction` request header that produced this response |
| `content` | `string` | Raw SOAP XML response body (UTF-8 string) |

**Return value:** `string` — the (possibly modified) response body that the runtime will parse.

```js
export default function(context) {
  context.register('extensions.cegid.y2.connectionInterceptor', {
    OnBeforeRequest: onBeforeRequest,
    OnAfterRequest: onAfterRequest,
  });
};

async function onBeforeRequest(url, headers, content) {
  // Rewrite URL for a custom Y2 endpoint
  const rewrittenUrl = url.replace('https://default-y2-host/', 'https://custom-y2-host/');
  return { Url: rewrittenUrl, Headers: headers, Content: content };
}

async function onAfterRequest(soapAction, content) {
  // Return response unchanged
  return content;
}
```

---

## Validation checklist for scripts

An agent reviewing a script against this document should verify:

- [ ] `context.register` is called with the exact endpoint name string (case-sensitive).
- [ ] All functions declared in the registration object match the method names defined in the interface (exact casing: `MapToY2`, `MapFromY2`, `Filter`, `Project`, `OnBeforeRequest`, `OnAfterRequest`).
- [ ] `MapFromY2` mutates `account` (second argument), not `data`.
- [ ] `MapToY2` mutates `data` (second argument), not `account`.
- [ ] `Filter` returns a boolean (`true` / `false`), not an object.
- [ ] `Project` returns an object with `AdvisorId` and `DisplayName` string properties.
- [ ] `OnBeforeRequest` returns `{ Url, Headers, Content }` — all three fields present.
- [ ] `OnAfterRequest` returns a string.
- [ ] No `null` values are pushed into `UserDefinedTexts`, `UserDefinedBooleans`, `UserDefinedDates`, `UserDefinedValues`, or `UserFields` arrays in `MapToY2`.
- [ ] Functions that are async (`OnBeforeRequest`, `OnAfterRequest`) return a Promise; synchronous functions (`MapFromY2`, `MapToY2`, `Filter`, `Project`) do not need to be async.
