# SDK oneentry Module Reference

```ts
const {
  Admins, AttributesSets, AuthProvider, Blocks, Discounts, Events, FileUploading,
  Filters, Forms, FormData, GeneralTypes, IntegrationCollections, Locales, Menus,
  Orders, Pages, Payments, ProductStatuses, Products, Search, Sitemap,
  Subscriptions, System, TemplatePreviews, Templates, UserActivity, UserGroups,
  Users, WS
} = defineOneEntry('your-url', { token: 'your-app-token' });
```

**Methods requiring user authorization** (call after `reDefine(refreshToken)` on the client):
Events, Orders, Payments, Subscriptions, Users, WebSocket

**Guest mode.** Cart/wishlist (`Users.getCart/...`), activity tracking (`UserActivity`) and recommendations Blocks work for **unauthorized guests** — the SDK sends the header `x-guest-id` instead of `Authorization`. Details — `.claude/rules/sdk-init.md` (section "Guest mode").

**Field `rating`** (aggregate rating) is now available in `IProductsEntity`, `IPagesEntity`, and `IUserEntity` — use it for stars on cards. Rating forms — form type `'rating'` (see `/create-reviews`).

**`langCode` — optional parameter** for most methods. The default language is set during SDK initialization. Pass it explicitly only in multilingual applications. All interfaces and types of returned values are imported from the root of the package: `import type { IPagesEntity } from 'oneentry'` (SDK ≥ 1.0.160, see `.claude/rules/typescript.md`).

> **Rarely used modules** (`GeneralTypes`, `IntegrationCollections`, `Templates`, `TemplatePreviews`, `System`) are described at the end of the file. They are rarely needed in regular site code: only `IntegrationCollections` supports writing, and `System` is for internal use. Types of returned values are from `oneentry`.

## Three different searches

**Three different searches (v1.0.161) — do not confuse.** The SDK now has three mechanisms, and the choice between them determines what can be found:

| What is needed | Method | Searches by |
| --- | --- | --- |
| One search string for the entire site | `Search.globalSearch(query, types?, …)` | names **and attribute values** of visible records, across 4 types: products / pages / blocks / discounts |
| Autocomplete within a single module | `Products.searchProduct` / `Pages.searchPage` / `Blocks.searchBlock` | only the name (substring) |
| "Find by meaning," not by letters | `<Module>.get…ByVectorSearch(body, langCode?, offset?, limit?)` | vector similarity of embeddings |

Semantic search with v1.0.161 is available in seven modules: `Products` (was earlier) plus `Admins`, `Discounts`, `FormData`, `Orders`, `Pages`, `Users`. The form is the same for all — `body = { queryText, vectorDistanceThreshold?, maxHits?, debug?, fallbackDefaultLocale? }` (`maxHits` — Top-K before pagination, default 100, maximum 500; `debug: true` adds a `distance` field to each element), the response is a container `{ items, total, indexReady, langCode? }`. **`fallbackDefaultLocale?: boolean` (since v1.0.188, default false):** when the requested `langCode` has no vector index yet, search by the project's default language (the first active one) instead of returning nothing; when the fallback triggers, the response carries a `langCode` field with the language actually searched (absent on an ordinary request). **`indexReady` (declared in the types since v1.0.172, `IVectorSearchResponse<T>`):** `false` — vectors for this entity and language are not built yet, the query was not embedded, and an empty `items` **does not mean** "nothing found": show "search is still indexing" or fall back to the ordinary search; `true` — an honest result. Before 1.0.172 the field arrived but the type did not declare it, so `res.indexReady` did not compile. The types of bodies (`IAdminsVectorSearch`, `IPagesVectorSearch`, …) and responses are imported from the root of the package: `import type { IAdminsVectorSearch } from 'oneentry'`. The vector index is enabled on the OneEntry project side — if it is not configured, the method will return `IError`, not an empty list; handle it through `isError` and degrade to regular search (see `.claude/rules/error-handling.md`).

## SDK changes by version (v1.0.155–1.0.164)

**Unified attribute normalization (v1.0.157).** Applies to **all** modules: a single `image`/`file` comes as an object (multiple files as an array), `groupOfImages` is always an array, `integer`/`float`/`real` are converted to a number, an unfilled attribute is always `null`, form fields `attributes` are sorted by `position`. Previously, some of this only worked in products/menus/forms/attribute-sets — code that read `value[0]` in blocks, pages, users, orders will break. Details and migration — `.claude/rules/attribute-values.md`.

**⚠️ Recommendations Blocks and vector search now return a response object (v1.0.158).** Ten recommendation methods of `Blocks` (`getCartComplement`, `getCartSimilar`, `getWishlistSimilar`, `getPersonalRecommendations`, `getRecentlyViewed`, `getRepeatPurchase`, `getTrending` and their `...ByProductIds` versions), `Products.getProductsByVectorSearch`, and `Events.getFormSubscriptions` previously returned an array, but now return `IProductsResponse` (`{ items, total, totalFound? }`) and `IFormSubscriptionsResponse` (`{ items, total }`). Code that did `.map` directly on the result or read `result[0]` will **silently receive `undefined`**. Migration — `result.items` (and `?? []` just in case):

```typescript
// ❌ before 1.0.158
const similar = await getApi().Blocks.getCartSimilar('cart_similar_block')
similar.map(...)                     // TypeError: similar.map is not a function

// ✅ since 1.0.158
const res = await getApi().Blocks.getCartSimilar('cart_similar_block')
if (isError(res)) return []
const similar = res.items ?? []
```

**Other type clarifications (v1.0.158).** There is no breaking behavior — the API returned this before, only declarations changed, but now they can be relied upon without casts: `ILocalizeInfo.plainContent` (plain text next to `htmlContent`); `IOrderStatus` + `axis`/`isCancelFinal`/`isFinalSuccess`/`isMapped`; `IBaseOrdersEntity.totalSum` — **number** (for `IOrderByMarkerEntity` it remains a string); a form without fields returns `attributes: []`, not `{}` (normalized in `_normalizeAttr`); flags `IFormAttribute` (`isLogin`, `isSignUp`, …) and `IFormLocalizeInfo.title` have become optional; `IAttributeSchemaItem` + `position`/`listTitles`/`listType`/`moduleIdentifier`/`parentId`/`splitParts`, while `initialValue`/`isPrice` are optional; `IProductsResponse.totalFound?`; `IContentApiEvent.module` is optional; `IDiscountsEntity.attributeSetId` and `IDiscountValue.maxAmount` — `number | null`; `ITimeIntervalRange.period` — `number | null`; `ITimeIntervalSchedule.fullMonth`/`selectedYear` are optional; `IProductBlockSimilarRule` has been rewritten to a real form (`{ id, title, attributeMarker, conditionMarker, conditionValue, statusMarker, pageUrls }`).

**Other type clarifications (v1.0.161).** ⚠️ **Breaking:** the field `attributeSetIdentifier` has been removed from `ITemplatesPreviewEntity` (`TemplatePreviews`) — the API no longer returns it, code accessing it will stop compiling. Extensions without breaking: `IAccountsEntity.type` (`Payments`) is now `'stripe' | 'yookassa' | 'midtrans' | 'xendit' | 'custom'` — do not write `type === 'stripe' ? … : 'custom'`; `IFilterParams.conditionMarker` (`Products`) received operators `'pat'` (pattern match), `'same'` (exact value match), and `'same_part'` (exact part value match); `IContentFilterItem.value` (`Filters`) has become `string | string[] | null` — for range nodes this is an array of range values, so check `Array.isArray` before string operations; `IFormDataSearchEntity` (`FormData`) — a new type of records from vector search by form-data, it has moderation fields (`status`, `ip`, `fingerprint`, `isUserAdmin`, `userIdentifier`, `entityIdentifier`, `parentId`), which are not in `IFormDataEntity`.

**⚠️ Breaking: `Pages.getConfigPageByUrl` removed (v1.0.162)** along with the type `IPageConfig` — the API removed the route `GET /api/content/pages/{url}/config`, it responds with `404`. Take the catalog output settings from the `config` field of the page itself: `page.config.rowsPerPage`, `page.config.productsPerRow`.

**Tail `limit` for Blocks recommendations (v1.0.162).** Eight methods (`getCartComplement`, `getCartSimilar`, `getWishlistSimilar`, `getPersonalRecommendations`, `getRecentlyViewed`, `getRepeatPurchase`, `getTrending`, `getFrequentlyOrderedProducts`) have accepted an optional `limit` as the last argument. By default, it **is not set**: without it, the number set in the block settings in the admin panel applies — do not hardcode the number if the content manager should manage it.

**Attribute reading helpers (v1.0.163) — do not write your own.** The package exports parsing of `attributeValues`, which was previously written manually in each project:

```typescript
import { getAttributeFile, getAttributeFiles, getAdditionalFields } from 'oneentry'

const cover = getAttributeFile(product.attributeValues.img)      // IAttributeFile | null — first file
const gallery = getAttributeFiles(page.attributeValues.photos)   // IAttributeFile[] — all files
const blurDataURL = cover?.previewLink?.default?.[0]             // ready base64-LQIP
const extra = getAdditionalFields(product.attributeValues.price) // Record<marker, IAttributeValue>
```

`getAttributeFiles` collapses both forms of `value` (single object and array) into one list, `getAdditionalFields` removes the empty **array** that the API returns instead of an object when there are no nested fields. Nearby — type guards `isFileAttribute`, `isStringAttribute`, `isNumberAttribute`, `isListAttribute` (plus the existing `isTimeIntervalAttribute`). Details — `.claude/rules/attribute-values.md`.

**New types (v1.0.163).** `IAttributeFile` is now exported from the root of the package — do not redeclare it manually. `ITypedAttributeValue` — a discriminated union by `type` (`IFileAttributeValue`, `IStringAttributeValue`, `INumberAttributeValue`, `IListAttributeValue`, `ITimeIntervalAttributeValue`), narrowing `value` in `switch`; the union is intentionally closed, types outside it (`entity`, `date`, custom) remain on the usual `IAttributeValue`. `IAttributeValues` has not changed — the transition is optional.

**Validation of attribute values (v1.0.163–164).** `AttributeValuesSchema` replaced `z.record(z.any())` in the schemas of admins, blocks, menus, pages, products, templates: the file part (`downloadLink`, nested `additionalFields`) is checked, the rest remains open. An unfilled file attribute is returned by the API as `value: ""`, and with v1.0.164 an empty string is considered an empty value — previously, each such product wrote a warning in the log about an unexpected file form.

**`IFormAttribute.multiselect` declared (v1.0.164).** For a form field of type `list`, the flag determines how to render it: `true` — multiple options from `listTitles` (checkboxes), `false` — one (radio buttons). The data was coming earlier, but due to the index signature `[key: string]: unknown`, the field was read as `unknown`, so it was often overlooked. The same flag exists in `IAttributeSchemaItem` (v1.0.162).

**Other type clarifications (v1.0.179).** No breaking behavior, but declarations were extended — rely on them without casts: `position` on a product, a block and a page became optional (`number → number?`) — read `entity.position ?? 0`; `IContentFilterItem` (`Filters`) gained `isVisible?: boolean`; the order declares `total?: string` (the string total on read endpoints, alongside `totalSum`); `ITemplatesPreviewEntity.width`/`height` narrowed to `number | null` (was `string | number | null`), and `getTemplatePreviews` made `langCode` optional; `IUserBody.formIdentifier` (body of `Users.updateUser`) is optional; a collection row's `formIdentifier` is returned only in the update response, not in the create response.

**Device metadata (v1.0.155).** Each module has `setDeviceMetadata(value)` and `getDeviceMetadata()` — override the header `x-device-metadata` (the API binds refresh tokens to it); there is also the option `config.deviceMetadata`. Needed for server-side OAuth code exchange — see `.claude/rules/sdk-init.md` (section "Device metadata") and `/create-google-oauth`.

## Admins

```ts
getAdminsInfo(body?: IAdminsFilterParams[], langCode?, offset?, limit?): IAdminEntity[]
getAdminsByVectorSearch(body: IAdminsVectorSearch, langCode?, offset?, limit?): IVectorSearchResponse<IAdminsResponse>   // semantic search, { items, total }
```

The "command/specialists" pattern: OneEntry admins with a designated set of attributes work as content entities (masters, doctors, trainers) — photo, rating, services-`entity`, schedule-`timeInterval`. The "team member" sign is a filled key attribute (for example, name): filter the list on your side, there is no separate flag.

- ⚠️ **Positional signature** (`body, langCode, offset, limit`) — an options object instead of positional arguments will return a 4xx envelope, not a list.
- ⚠️ **Default `limit` = 30**: a call without arguments silently returns only the first page — part of the admins "disappears" without an error (classic: "32 masters in CMS, 30 on the site"). Always pass an explicit `limit` or paginate.
- `body` — the same `IFilterParams[]` as in Products (filters by attribute values); types — from `oneentry`.

## AttributesSets

```ts
getAttributes(langCode?, offset?, limit?, typeId?, sortBy?): IAttributesSetsResponse
getAttributesByMarker(marker, langCode?): IAttributesSetsEntity[]   // actual response form — attributes, see note
getSingleAttributeByMarkerSet(setMarker, attributeMarker, langCode?): IAttributesSetsEntity
getAttributeSetByMarker(marker, langCode?): IAttributeSetsEntity    // SET object, not attribute
```

- Do not confuse the two types: **`IAttributesSetsEntity`** — a separate attribute (`{ marker, type, value, position, listTitles, validators, localizeInfos, additionalFields }`); **`IAttributeSetsEntity`** — a set object (`{ id, identifier, title, schema, isVisible, type: { id, type }, position }`). Since v1.0.155, the set has removed the fields `typeId` and `properties` — read the type of the set from `type.id` / `type.type`.
- `getAttributesByMarker` returns an array of **attributes** (`IAttributesSetsEntity[]`, without `id`/`identifier`/`schema`), not sets. Since v1.0.158 this has been reflected in the types; until 1.0.157 inclusive, d.ts declared `IAttributeSetsEntity[]` — do not trust the declared type here on the old SDK.
- **v1.0.177:** `IAttributesSets` declares all 4 methods; `IAttributeSchemaItem` declares the form flags (`isLogin`, `isSignUp`, `isPassword`, `isNotification*`) and `isProductPreview` / `previewTemplateId`; `additionalFields` is `Record<string, { type, value }>`, not nested attributes; the attribute's `multiselect` is declared and is not cut by validation.
- **A set's `position` is its number in the current output**, not a property of the set: it changes with `sortBy`/`typeId`, and by marker it is always `1` (CMS-1169). `sortBy: 'id'` sorts in descending order. `offset` of `getAttributes` works (CMS-1097 shipped 2026-10-29; on older platform builds `offset` was ignored — there fetch everything with a single `limit`).
- **⚠️ Language without translation:** `getAttributeSetByMarker` and `getAttributes` do not apply `langCode` — in a language without translation the SDK returns raw maps (`listTitles: { en_US: [...] }`, CMS-1167), while `getAttributesByMarker` returns `listTitles: []` (CMS-1168). For forms in a second language check `Array.isArray(attr.listTitles)` and, if necessary, read the set in the default language.

## AuthProvider

```ts
signUp(marker, body: ISignUpData, langCode?): ISignUpEntity   // formData: FormDataType | FormDataType[] — since v1.0.175
generateCode(marker, userIdentifier, eventIdentifier): void
checkCode(marker, userIdentifier, eventIdentifier, code): boolean
activateUser(marker, userIdentifier, code): boolean
auth(marker, body: IAuthPostBody): IAuthEntity   // body.code? — since v1.0.179: one-time code for code-based login
refresh(marker, token): IAuthEntity
logout(marker, token): boolean
logoutAll(marker): boolean
changePassword(marker, userIdentifier, eventIdentifier, code, newPassword, repeatPassword?, type?): boolean
getAuthProviders(langCode?, offset?, limit?): IAuthProvidersEntity[]
getAuthProviderByMarker(marker, langCode?): IAuthProvidersEntity
getActiveSessionsByMarker(marker): IActiveSession[]
oauth(marker, body: IOauthData, langCode?): IAuthEntity   // session tokens ({ accessToken, refreshToken, userIdentifier }), NOT user object
```

> ⚠️ **Before v1.0.177, signing in with an open session counted a wrong password twice:** the API answers `401` both to a wrong password and to an expired token — the SDK renewed the open session and retried `auth` with the same password. Since 1.0.177 `auth`/`signUp`/`oauth` go without the current session and without a refresh. A failed `logout`/`logoutAll` before 1.0.177 wiped the tokens of a live session (the error object is "truthy") — check the result strictly with `=== true`. `oauth` since 1.0.177 saves the tokens to state. `authData` values must be strings only (a number → `400`).
>
> v1.0.179: the `auth` body accepts `code?: string` — a one-time code for providers with code-based login; the response declares `isConfirmed?: boolean` (whether the user is confirmed).
>
> v1.0.175: `formData` of `signUp` and `Users.updateUser` is `FormDataType | FormDataType[]`: a field value shaped by its type (a date `{ fullDate, formattedValue, formatString }`, a text `{ htmlValue }`, a list, a file), not only a string. Before 1.0.175 the type was `IAuthFormData` with `value: string`, and such fields did not compile without a cast. Pass a file as the descriptor `FileUploading.upload` returns — these methods do not upload a `File`/`Blob` themselves.
>
> v1.0.157: in `ISignUpEntity` (response from `signUp`) `attributeSetId` and `attributesSets` have been declared — the API returned them, but with `validation.enabled` they were cut from the response.

## Blocks

```ts
getBlocks(type?: BlockType, langCode?, offset?, limit?, markers?: string[]): IBlocksResponse   // markers? — since v1.0.179: restrict the result to a list of block markers
getBlockByMarker(marker, langCode?, offset?, limit?): IBlockEntity
searchBlock(name, langCode?): ISearchBlock[]

// Recommendations / personalization (signPrice? — marker of the order storage for price fixation:
// products are returned with the signed price signedPrice, which is passed in products[] of the order)
getFrequentlyOrderedProducts(productId, marker, langCode?, signPrice?, limit?): IFrequentlyOrderedProductsResponse
getCartComplement(marker, langCode?, signPrice?, limit?): IProductsResponse
getCartComplementByProductIds(marker, body: IBlockProductsLookup): IProductsResponse
getCartSimilar(marker, langCode?, signPrice?, limit?): IProductsResponse
getCartSimilarByProductIds(marker, body: IBlockProductsLookup): IProductsResponse
getWishlistSimilar(marker, langCode?, signPrice?, limit?): IProductsResponse
getWishlistSimilarByProductIds(marker, body: IBlockProductsLookup): IProductsResponse
getPersonalRecommendations(marker, langCode?, signPrice?, limit?): IProductsResponse
getRecentlyViewed(marker, langCode?, signPrice?, limit?): IProductsResponse
getRepeatPurchase(marker, langCode?, signPrice?, limit?): IProductsResponse
getTrending(marker, langCode?, signPrice?, limit?): IProductsResponse

// Slider (only for block slider_block): tree of slides as a flat pre-order array
getSlides(marker): IBlockSlidesResponse
```

- `...ByProductIds` — versions by explicit list: `body: IBlockProductsLookup = { productIds: number[], langCode?, limit?, signPrice? }`. Versions without `ByProductIds` take the cart/wishlist **from context** (authorized user or guest by `x-guest-id`).
- `BlockType` has been supplemented with values: `'frequently_ordered_block'`, `'trending_block'`, `'recently_viewed_block'`, `'repeat_purchase_block'`, `'slider_block'`, `'personal_recommendations_block'`, `'cart_complement_block'`, `'cart_similar_block'`, `'wishlist_similar_block'`. Take the block marker in the OneEntry admin → Blocks.
- **`BlockType` without `'none'` (v1.0.172).** The platform has no such type (`GeneralTypes.getAllTypes()` does not return it), and a filter by it answered `400 type must be a valid enum value` — now it is a compile error. `'service'` stays: that is the platform's own name for the type. The `type` filter of `getBlocks` and `Templates.getTemplateByType` accepts `'service'` in lowercase (CMS-1073 shipped 2026-10-29; `'Service'` answers `400`). On platform builds before that date `'service'` gave `400` — there fetch all and pick by `type` on the client.

## Discounts

```ts
getAllDiscounts(langCode?, offset?, limit?, type?: 'DISCOUNT' | 'BONUS' | 'PERSONAL_DISCOUNT'): IDiscountsResponse
getDiscountByMarker(marker, langCode?): IDiscountsEntity
validateDiscountsCoupon(code): ICouponValidationResult     // { valid, coupon?, error? }
getBonusBalance(): IBonusBalanceEntity                      // ⚠️ user — { balance }
getBonusHistory(type?, dateFrom?, dateTo?, discountId?, moduleId?, isAdmin?, offset?, limit?): IBonusHistoryResponse  // ⚠️ user; offset/limit — since v1.0.177
getDiscountsByVectorSearch(body: IDiscountsVectorSearch, langCode?, offset?, limit?): IVectorSearchResponse<IDiscountsResponse>  // semantic search
```

- `validateDiscountsCoupon` checks the coupon without binding to the cart; to calculate a discount on a specific cart, use `Orders.previewOrder` (see `.claude/rules/orders.md`).
- Bonuses: `getBonusBalance` / `getBonusHistory` require user authorization. `IBonusTransactionType` = `'ACCRUAL' | 'USAGE' | 'REDUCE' | 'REVERSAL_ACCRUAL' | 'REVERSAL_USAGE' | 'EXPIRATION'`. Dates `dateFrom`/`dateTo` must be full ISO only (`2026-01-01T00:00:00.000Z`); a bare date → `400`.
- **Bonus amounts are decimal strings since v1.0.179.** `amount` is declared `string` (`"100.00"`), `remainingAmount` is `string | null`. Cast to a number (`Number`/`parseFloat`) before arithmetic and comparisons.
- **Since v1.0.181 the discount condition shape `IDiscountCondition` is corrected:** `{ id, conditionType, entityIds: { id, isNested }[], value }`. The field is **`conditionType`** (not `type`), and `value` is an object whose shape depends on the condition type (e.g. `{ amount }` for `MIN_CART_AMOUNT`, `{ value, condition }` for `ATTRIBUTE`). It used to be wrongly typed `{ type, value: string }` — code reading `condition.type` got `undefined`.
- Coupon code: case does not matter, but **surrounding spaces are not trimmed** (`" CODE "` → `Coupon not found`) — do `trim()` before the call; an empty code → IError `400 Coupon code is required`, not `{ valid: false }`. `validate` answers `valid: true` even for a discount with an expired `endDate` — check the term by the discount's own `startDate`/`endDate`.
- Before v1.0.177 `getAllDiscounts`/`getDiscountByMarker` unwrapped the response by the client's language, not by the call's `langCode`.
- ⚠️ **`getBonusHistory` returns the container `{ items, total }`, not an array (corrected in the types in v1.0.168).** Until then the method was declared as `IBonusTransactionEntity[]`, and code written from the type read `.length` off an object and got `undefined`. An account with no transactions gives `{"items":[],"total":0}`.

## Events ⚠️ require authorization

```ts
// Subscriptions to products (availability / price)
getAllSubscriptions(offset?, limit?): ISubscriptions
subscribeByMarker(marker, productId, langCode?, threshold?): boolean | IError   // threshold? — since v1.0.179: price threshold that triggers the notification when crossed (minimum 0)
unsubscribeByMarker(marker, productId, langCode?): boolean | IError

// Subscriptions to form events
subscribeToForm(marker, body: ISubscribeFormEvent): boolean | IError   // body: { formDataId, status? }
unsubscribeFromForm(marker, body: ISubscribeFormEvent): boolean | IError
getFormSubscriptions(offset?, limit?): IFormSubscriptionsResponse   // [{ eventMarker, formDataId }]

getAllEvents(): IContentApiEvent[]                               // requires user sign-in: app token → 401
```

> ⚠️ **Breaking (v1.0.157):** `subscribeByMarker`, `unsubscribeByMarker`, `subscribeToForm`, `unsubscribeFromForm` now truly return `IError` on API refusal. Until 1.0.157, the general helper only caught exceptions, and with `isShell: true` (default), the SDK **returns** the error instead of throwing it — thus, any refusal was reported as `true`. Check strictly: `if (result === true)`, `if (result)` will skip the error object. The same pitfalls were present in `Subscriptions.cancelSubscription` / `recoverSubscriptions`.
>
> Since v1.0.172 these six methods **throw** `IError` with `isShell: false`, like the rest of the SDK. Before 1.0.172 they returned the error as a value in this mode, and a `try/catch` around the call never fired.
>
> ⚠️ `getAllEvents` requires user authorization (JSDoc SDK 1.0.177) — with an app token alone the method returns `401` (verified on js-sdk-tests 2026-10-30). Without a signed-in user, look for event markers in the admin panel → Events, through the admin API (`GET /api/admin/events`, rule `admin-api`). The existence of an event cannot be checked with trial `generateCode`/`checkCode` — they mask the error (see `.claude/rules/auth-provider.md`).
>
> ⚠️ **Before v1.0.177 a dropped connection looked like success:** with `isShell: true` these methods (and `cancelSubscription`, `recoverSubscriptions`, `FileUploading.delete`, `trackUserActivity`) returned `true` if the request never reached the server. Since 1.0.177 — `IError` with `statusCode: 0`. On the old SDK, re-read the list after a "successful" unsubscribe/cancel.
>
> Subscription pagination is not applied by the platform (CMS-1172): `getAllSubscriptions` / `getFormSubscriptions` always return the whole list — do not page through it. A subscription's `locale` is not checked and is not part of the key (CMS-1173). `getAllEvents` requires sign-in; an event's `localizeInfos` comes only in `en_US` — in another client language it is a raw map `{ en_US: { title } }` (CMS-1167).
>
> Do not confuse with the **Subscriptions** module (paid subscriptions) — these are different entities. `Events.getAllSubscriptions` → user subscriptions to products (`ISubscriptions`); `Subscriptions.getAllSubscriptions` → available paid plans (`ISubscriptionEntity[]`, v1.0.157).

## FileUploading

```ts
upload(file: File | Blob, fileQuery: IUploadingQuery): IUploadingReturn[]   // fileQuery is required — since v1.0.173
delete(filename, fileQuery: IDeleteFileQuery): boolean   // fileQuery: { type, entity, id, template? } — dedicated type since v1.0.192 (CMS-1128); true on success since v1.0.172, before that {} arrived (empty 200 body)
createFileFromUrl(url, filename, mimeType?): Promise<File>   // since v1.0.177 throws Error on non-2xx (previously a 404 page became a "file")
getFile(id, type, entity, filename, template?, preview?): Response   // raw fetch Response, including on error — check response.ok; template is ignored by GET; preview? — since v1.0.179: return the stored preview of the file instead of the file itself

// Public search inside the content of files attached to records (v1.0.167)
searchFileContent(query, langCode?, extensions?, ownerTables?, localeCodes?, onlyTruncated?, offset?, limit?, correct?): IFileSearchResponse   // correct? — since v1.0.179: typo-correct the query (default true); the response echoes back the query field
```

> ⚠️ **`fileQuery` of `upload` and `delete` is required, and `type`, `entity`, `id` are required inside it (v1.0.173).** Without any of the three the endpoint answers `400 type should not be empty; entity should not be empty; id should not be empty`, and `delete` without `type` does not remove the file. Before 1.0.173 the types declared all of this optional — the call compiled but could never succeed; now it is a compile error. Pass it in full: `upload(file, { type: 'page', entity: 'editor', id: 4965 })` and the same `fileQuery` in `delete`. `width`, `height`, `compress`, `template` stay optional. A file field in `postFormsData` is not affected: there `fileQuery` can still be omitted.
>
> **File name in `delete`/`getFile` is encoded since v1.0.177** — before it, a `#` in the name cut off `type/entity/id`, and `&id=` injected parameters. The platform does not validate `id`/`entity` on upload (CMS-1176): pass a positive integer `id` and an `entity` from `[a-z0-9_-]`. `getFile` on a missing file answers `404` with a JSON body, but the `content-type` is by extension (`image/png`) — do not judge the file by the header. On js-sdk-tests file indexing is off: `searchFileContent` is always empty (`warnings: ["processing_disabled"]`).

> **`searchFileContent` (v1.0.167)** — the unit of the result is a **file, not a fragment**: one `snippet` per file even when the document matches on many pages, with `snippet.pageFrom` for paged formats. The match inside `snippet.text` is wrapped in the control characters `U+0002` / `U+0003`, **not HTML** — replace them with your own highlighting before rendering. `query` needs at least 3 characters (`400` otherwise), `limit` is capped at 50 (default 10). The result is narrowed by access: only files of visible records in sections enabled in project settings, personal sections only down to the caller's own records, the admins section never. A separate `403` means the feature is not in the project tariff. Not every stand has the endpoint yet — older builds answer `404`.

> `IUploadingReturn` now contains `contentType: string` (MIME type of the uploaded file).

## Filters

```ts
getFilterByMarker(marker, langCode?): IContentFilter            // tree of items (IContentFilterItem[])
```

Content filter — a customizable tree of nodes (pages, products, attributes, discounts, bonuses, payment methods). `IContentFilterItem.type` = `'page' | 'product' | 'admin' | 'attribute' | 'discount' | 'personal-discount' | 'bonus' | 'payment-method' | 'custom'`. Nodes are nested through `children`. Public (app-token).

## Forms

```ts
getAllForms(langCode?, offset?, limit?): IFormsResponse   // paginated: { total, items: IFormsEntity[] } — iterate over .items
getFormByMarker(marker, langCode?): IFormsEntity
```

> `IFormsEntity.type` narrowed to `'order' | 'sign_in_up' | 'collection' | 'data' | 'rating' | null`. `IFormConfig` (element `moduleFormConfigs`) received the field `exceptionIds?: string[]`. Since v1.0.179 `IFormsEntity` declares `formId?: number` and `moduleId?: number`. Since v1.0.180 `IFormConfig` gained `showAggregatedRating?: boolean | null` (whether to show the entity's aggregated rating; the Content API returns it in the form config of products/pages/blocks). Since v1.0.187 the form entity itself declares a top-level `isVisible: boolean` — the Content API returns it on every form (both in the list and by marker).

## FormData

```ts
postFormsData(body: IBodyPostFormData, langCode?): IPostFormResponse
getFormsDataByMarker(marker, formModuleConfigId, body?: IFormsDataFilter, isExtended?, langCode?, offset?, limit?, isNested?): IFormsByMarkerDataEntity   // isNested? — since v1.0.179: replies nested under their parent instead of a flat list
updateFormsDataByid(id, body: IBodyPostFormData, langCode?): IUpdateFormsData   // ⚠️ user; since v1.0.179 body is required and typed like postFormsData (+langCode)
updateFormsDataStatusByid(id, body: { status: FormDataStatus }): boolean   // ⚠️ user; since v1.0.181 body is required and typed (status ∈ sent|moderation|approved|banned|deleted)
deleteFormsDataByid(id): boolean                          // ⚠️ user
getFormsDataByVectorSearch(body: IFormsDataVectorSearch, langCode?, offset?, limit?): IVectorSearchResponse<IFormsDataSearchResponse>  // semantic search
```

Update/delete methods require user authorization (call after `reDefine(refreshToken)`); `postFormsData` and `getFormsDataByMarker` work with app-token.

> ⚠️ **`updateFormsDataByid` since v1.0.179: `body` is required and typed `IBodyPostFormData`** (was `body?: object`). A `langCode?` was added, and the SDK now wraps the flat `formData` array under the language itself, exactly like `postFormsData`. Pass a body of the same shape as `postFormsData`; the old call with an arbitrary `object` or no body will no longer compile.

> `IPostFormResponseData.fingerprint` is now `string | null` (for anonymous / app-token submissions it comes as `null`).

> Since v1.0.188 the `postFormsData`/`updateFormsDataByid` response carries a top-level `createdDate?: string | null` (submission time; `null` in the live payload, not yet in the swagger — filed under CMS-1732). Added to `IUpdateFormsData` and the Zod schema, otherwise strictMode would strip it.

**Filter `getFormsDataByMarker` is typed (v1.0.163)** — `IFormsDataFilter` = `{ entityIdentifier?, parentId?, userIdentifier?, status?: FormDataStatus[], dateFrom?, dateTo? }`; previously it was just `object`, and no one caught the typo. Three traps:

- **An unknown filter field answers `400`.** `statuses: ['approved']` instead of `status` → `400 property statuses should not exist` (the `IFormsDataFilter` type catches the typo at compile time). The field `entityparentIdentifier` does not exist: replies to a record are selected through `parentId`.
- **A non-existent marker or someone else's `formModuleConfigId` → `200 { items: [], total: 0 }`**, not `404`: an empty list does not prove the form exists. `limit` from `1`, `offset` from `0`, otherwise `400`; `dateFrom`/`dateTo` — `YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS`. With `offset` past the end of the list `total` comes back `0` (platform bug CMS-1147) — count pages from the first page.
- **`formData` values on read are not the submit shapes** (numbers as strings, `text` — an array without `plainValue`, `list` — `["1"]`, files — an array). The per-type table is in `forms.md`, "Reading a record". The types describe this since v1.0.176.
- **`status` — only an array** and only from the set `sent | moderation | approved | banned | deleted` (type `FormDataStatus`). A string instead of an array or another value → `400 each value in status must be a valid enum value`.
- **`formData` comes wrapped in language.** The raw response from the API — `formData: { "en_US": [ … ] }`; the SDK unwraps it and returns an array under the requested `langCode`. Code written based on the response from curl or the admin panel reads `formData[langCode]`, gets `undefined`, and renders an empty list without errors.

> `IBodyTypeImageGroupOfImages.type` until v1.0.163 contained a typo `'groupOfImage'` — a value that the API rejects (`400 formData's marker '…' type must be one of […]`), and the editor auto-completed it. The correct value is `'groupOfImages'`. The form of the attached file is `IImageValue` / `IFileValue`, and this is **not** what `FileUploading.upload` returns (there is `contentType`, which form-data rejects).

> **Markers are encoded in the path (v1.0.176).** Before 1.0.176 a marker went into the URL as is: `getFormsDataByMarker('..', id)` ended up at `POST /api/content/form-data/` (record creation), and `#` or `?` in a marker cut off or replaced the query. Now every `${marker}` goes through `_pathSegment` — an invalid marker gets `400 marker must match …`. Still validate a marker taken from the URL or user input (`/^[A-Za-z][A-Za-z0-9_-]*$/`) before the call. **Since v1.0.177** page URLs are encoded too (`getPageByUrl`, `getProductsByPageUrl` etc. — per segment, `/` is preserved; before 1.0.177 `getProductsByPageUrl('../../all')` returned the whole catalog), as are ids in `Orders`/`Products` paths and `langCode` in the query (before 1.0.177 `'en_US&limit=1'` injected a parameter).

## Locales

```ts
getLocales(): ILocalEntity[]
```

## Menus

```ts
getMenusByMarker(marker, langCode?): IMenusEntity
```

> Since v1.0.179 menu items declare `isVisible: boolean` — whether to show the item; honor it when rendering.

## Orders ⚠️ require authorization

```ts
getAllOrdersStorage(langCode?, offset?, limit?): IOrdersEntity[]
getAllOrdersByMarker(marker, langCode?, offset?, limit?): IOrdersByMarkerEntity
getOrdersStorageByMarker(marker, langCode?): IOrdersEntity
getOrderByMarkerAndId(marker, id, langCode?): IOrderByMarkerEntity
getOrderById(id, langCode?): IOrderByMarkerEntity               // v1.0.167 — same order, no storage marker needed
previewOrder(body: ICreateOrderPreview, langCode?): IOrderPreviewResponse   // since v1.0.179 no auth required — a guest can preview too (only products are needed)
createOrder(marker, body: IOrderData, langCode?): IBaseOrdersEntity
updateOrderByMarkerAndId(marker, id, body: IOrderData, langCode?): IBaseOrdersEntity
getAllStatusesByStorageMarker(marker, langCode?, offset?, limit?): IOrderStatus[]

// Returns (refund requests) by order
getRefunds(id): IRefundRequest[]
createRefundRequest(id, body: ICreateRefundRequest): IRefundRequest    // body: { products: Record<string, { quantity }>, note? }
cancelRefundRequest(id): boolean

// Semantic search for orders of AUTHORIZED user
getOrdersByVectorSearch(body: IOrdersVectorSearch, langCode?, offset?, limit?): IVectorSearchResponse<IOrdersByMarkerEntity>
```

> Bonuses and coupons: `ICreateOrderPreview` / `IOrderData` accept `couponCode`, `additionalDiscountsMarkers`, `bonusAmount`; responses (`IBaseOrdersEntity`, `IOrderPreviewResponse`) return `bonusApplied`, `totalDue`, `discountConfig`. Split payment (`IOrderSplit`) and `discountConfig` come in `getOrderByMarkerAndId`. Elements `products` in body — `{ productId, quantity, signedPrice? }`: `signedPrice` take from the product obtained with the `signPrice` parameter (price fixation, v1.0.154). Details — `.claude/rules/orders.md`.
>
> Order statuses (v1.0.157, fields declared in types — previously validation cut them out): in `IOrderByMarkerEntity` (`getOrderByMarkerAndId`, `getAllOrdersByMarker`) — `fulfillmentStatusIdentifier`, `fulfillmentStatusLocalizeInfos`, `paymentStatusIdentifier`, `paymentStatusLocalizeInfos` (each `null` until the status is assigned); in `IBaseOrdersEntity` (`createOrder`, `updateOrderByMarkerAndId`) — `statusLocalizeInfos` (localized status name). If the project included `validation.enabled`, these fields did not reach the code at all until 1.0.157.

## Pages

```ts
getRootPages(langCode?): IPagesEntity[]
getPages(langCode?): IPagesEntity[]
getPageById(id, langCode?): IPagesEntity
getPageByUrl(url, langCode?): IPagesEntity
getChildPagesByParentUrl(url, langCode?): IPagesEntity[]
getBlocksByPageUrl(url, langCode?): IPositionBlock[]
searchPage(name, url?, langCode?, correct?): IPagesEntity[] | IPageSearchResult[]   // ⚠️ form depends on traficLimit; langCode works since v1.0.172; correct? — since v1.0.179: typo correction (default true)
getPagesByVectorSearch(body: IPagesVectorSearch, langCode?, offset?, limit?): IVectorSearchResponse<IPagesResponse>   // semantic search, { items, total }
```

> `IPagesEntity.type` is now typed as `PageType` = `'catalog_page' | 'common_page' | 'error_page' | 'external_page'` (a subset of `BlockType`). `categoryPath` has become `string | null` (for nested pages it comes as `null`). Since v1.0.179 the field `nestedBlocks?: IBlockEntity[] | string[]` is declared — the page's nested blocks (as objects or as markers).
>
> `searchPage` with `traficLimit: true` returns short cards `IPageSearchResult` (`{ id, title }`) — see the Products section, there is also a type narrowing pattern. Since v1.0.157, this mode has skipped the useless pass for templates (short cards do not have `templateIdentifier`).
>
> ⚠️ **Before v1.0.172 `searchPage` searched only in the default language:** the SDK sent `lang=` instead of `langCode=`, and the platform ignored it. A word of the second locale was not found, while English matches were loaded in the requested locale, and the `404`s of pages that failed to load came back **as array elements** — `page.localizeInfos.title` crashed. Since 1.0.172 the search runs in the given `langCode`, and a page that could not be loaded is left out of the result. On a multilingual site require `oneentry` ≥ 1.0.172.
>
> `getBlocksByPageUrl` enriches blocks with products (v1.0.153): for a block `type: 'product_block'` appears `products?: IProductsEntity[]`, for `type: 'similar_products_block'` — `similarProducts?: IProductsResponse` (`{ total, items }`); separate requests for products of the block are not needed. With `traficLimit: true` in the SDK config, enrichment is disabled; on a loading error, since v1.0.177 — an empty value of the declared type (`products: []`, `similarProducts: { items: [], total: 0 }`; before 1.0.177 an error object or `[]` could land there) — access is only optional: `block.products ?? []`, `block.similarProducts?.items ?? []`.
>
> `getChildPagesByParentUrl(url)` / `getPageByUrl(url)` take the page's own `pageUrl`, **not a nested path**: `blog/blog1` → `404`.
>
> **Language (v1.0.177):** before 1.0.177 `Blocks.*`, `Pages.getBlocksByPageUrl` and page templates unwrapped the response by the client's language, not by the call's `langCode` — in another language `block.localizeInfos` stayed `{ en_US: { title } }`. Since 1.0.177 — by the call's language.
>
> **⚠️ Quick search `searchPage` / `searchBlock`:** `_` and `%` in `name` work as LIKE wildcards (CMS-1157) — strip them from user input before the call. A quote no longer crashes the query (CMS-1049 shipped 2026-10-29).

## Payments ⚠️ require authorization

```ts
getSessions(offset?, limit?): ISessionsEntity
getSessionById(id): ISessionEntity
getSessionByOrderId(id): ISessionEntity[]   // always an array, [] for an order with no sessions — since v1.0.177 so in the type too
createSession(orderId, type: 'session'|'intent', automaticTaxEnabled?, nextStages?): ISessionEntity   // paymentUrl for redirect (+ clientSecret when 'intent'); nextStages?: Record<string, string[]> — since v1.0.179: stage-by-stage (partial) payment, a map "stage number → markers of the attributes that price it"
getAccounts(langCode?): IAccountsEntity[]   // langCode — since v1.0.177
getAccountById(id, langCode?): IAccountsEntity

// Payment progress of an order: stages and whether they are paid (v1.0.167)
getPaymentStagesByOrderId(id): IPaymentProgress
```

> ⚠️ **Node.js / SSR: before v1.0.177 token refresh worked only from `AuthProvider`.** Each module had its own device fingerprint, and a refresh from `Payments` / `Orders` / any other module got `400 Provided token is incorrect` — the session broke on every access-token expiry. Since 1.0.177 the fingerprint is shared across the client. It did not reproduce in the browser.
>
> The platform since 2026-10-29 (CMS-1091/1092): `getSessions` and `getSessionByOrderId` return only the signed-in user's sessions (someone else's order's sessions — `[]`), and `getAccounts` does not return the Stripe webhook secret (`signingSecretKey` removed from the type in v1.0.177). A subscription session has no order: `orderId: null` (type `number | null` since v1.0.177). On older platform builds, do not output or log `getSessions`/`getAccounts` responses to the client.
>
> **`getPaymentStagesByOrderId` (v1.0.167)** — an order can be paid in parts rather than in one payment. `partial` says which case it is, `completed` says whether anything is left to pay, and each entry of `stages` carries `marker`, `sessionId` (`number | null`; nullable since v1.0.179, type corrected `string → number` in v1.0.186 — an unpaid stage has no session yet), `productId`, `title`, `value` and a `status` of `'planned' | 'completed'`.

## Products

`body: IFilterParams[]` — a required parameter, but by default `[]`. If filters are not needed, it can be omitted.

```ts
getProducts(body?: IFilterParams[], langCode?, userQuery?: IProductsQueryBase): IProductsResponse
getProducts(body, langCode, userQuery, aggregate: IProductsAggregate): IAggregatedProductsResponse   // overload: aggregate travels top-level next to filter (NOT inside the filter); v1.0.181 (argument) / v1.0.184 (typed overloads — without aggregate → IProductsResponse)
getProductsEmptyPage(body?, langCode?, userQuery?): IProductsResponse   // ⚠️ POST, products without a category, { items, total }
getProductsEmptyPage(body, langCode, userQuery, aggregate: IProductsAggregate): IAggregatedProductsResponse   // overload v1.0.189 (CMS-1108)
getProductsByPageId(id: number, body?, langCode?, userQuery?): IProductsResponse
getProductsByPageId(id, body, langCode, userQuery, aggregate: IProductsAggregate): IAggregatedProductsResponse   // overload v1.0.184
getProductsPriceByPageUrl(url, langCode?, userQuery?: IProductsPriceQuery): IProductsInfo
getProductsByPageUrl(url, body?, langCode?, userQuery?): IProductsResponse
getProductsByPageUrl(url, body, langCode, userQuery, aggregate: IProductsAggregate): IAggregatedProductsResponse   // overload v1.0.184
getRelatedProductsById(id, langCode?, userQuery?: IProductsRelatedQuery): IProductsResponse
getProductsByIds(ids: string, langCode?, userQuery?: IProductsByIdsQuery): IProductsEntity[]   // userQuery — ONLY { signPrice? }
getProductById(id, langCode?, isNormalized?, signPrice?): IProductsEntity   // isNormalized — deprecated, the API does not read it; signPrice? — since v1.0.179: fix the price under an orders-storage marker, the product comes with signedPrice
getProductBlockById(id, langCode?): IProductBlock[]   // langCode — since v1.0.177; before it, blocks in a second language stayed {en_US:{…}}
searchProduct(name, langCode?, url?, correct?): IProductsEntity[] | IProductSearchResult[]   // ⚠️ form depends on traficLimit; url? — search within a category, correct? — typo correction (default true), both since v1.0.179
getProductsByVectorSearch(body: IVectorSearchProducts, langCode?, offset?, limit?, signPrice?): IVectorSearchResponse<IProductsResponse>  // semantic (vector) search; signPrice? — since v1.0.191 (CMS-1109)
getProductsCount(body?, langCode?): IProductsCount   // langCode — since v1.0.179
getProductsCountByPageId(id: number | string, body?, langCode?): IProductsCount   // takes a number too since v1.0.174, like getProductsByPageId; langCode — since v1.0.179
getProductsCountByPageUrl(url, body?, langCode?): IProductsCount   // langCode — since v1.0.179
```

- Per-method query types (v1.0.154), all exported from the SDK: base `IProductsQueryBase = { offset?, limit?, sortOrder?: 'DESC'|'ASC', sortKey?: 'id'|'position'|'title'|'date'|'price'|'status', signPrice? }` (`'status'` — since v1.0.172) — for `getProducts` / `getProductsEmptyPage` / `getProductsByPageId` / `getProductsByPageUrl`. For `getRelatedProductsById` — `IProductsRelatedQuery` (base + `statusMarker?`, `templateMarker?`, `relationMode?: 'global' | 'local'` — since v1.0.172: `'global'` (default) — the usual chain of the relation template's conditions, `'local'` — product `id` itself must satisfy the template condition); for `getProductsPriceByPageUrl` — `IProductsPriceQuery` (base **without** `sortKey`, + `statusMarker?`); for `getProductsByIds` — `IProductsByIdsQuery` (only `signPrice?`: pagination and sorting this endpoint no longer accepts, extra fields — TS error). `IProductsQuery` — deprecated alias `IProductsQueryBase`, do not use in new code.
- **`additional.prices` is the price range of the whole catalog**, the same for every product and independent of the filter (`{min:51, max:180}` for products priced 51 and 150). Good for the bounds of a price slider, not for a specific product's "price from–to".
- **No language fallback:** a product without a translation for `langCode` — `getProductById` → `404 Product not found`, and it is absent from lists. `limit` is an integer from `1` (`0`/`1.5` → `400`); `signPrice` with a non-existent storage crashes the whole request with `404`. In `getProductsByIds` unknown ids are dropped, duplicates are collapsed, a non-numeric id → `400`.
- **Counts depend on language since v1.0.179.** `getProductsCount` / `...ByPageId` / `...ByPageUrl` gained `langCode?` (defaults to the language from `defineOneEntry`) and now count the products visible in that language. `langCode` must be one of the project's active languages — an inactive one answers `400 langCode must be one of the active languages`. Before 1.0.179 the counts ignored language and in a language with an empty catalog still counted all products (the former CMS-1201 behavior).
- **An unknown key in `IFilterParams` is silently ignored by the API** (a typo returns the whole catalog, platform bug CMS-1158) — take filter keys only from the type. In `searchProduct` the characters `_` and `%` work as wildcards (`_` finds everything, CMS-1157) — escape or strip them from user input.
- `getProductsByVectorSearch` — `body: IVectorSearchProducts = { queryText, vectorDistanceThreshold?, maxHits?, debug?, fallbackDefaultLocale? }`. Semantic search by the meaning of the request (not by substring, like `searchProduct`).
- `getProductsEmptyPage` — **POST**, returns `IProductsResponse` (`{ items, total }`), like `getProducts`. Before v1.0.172 the method was declared as `IAggregatedProductGroup[]`, but the API and the SDK always returned `{ items, total }`. Since v1.0.183 `IAggregatedProductGroup` is **NOT deprecated**: it is the `items` element of `IAggregatedProductsResponse`, returned by the aggregate overloads of `getProducts`/`getProductsEmptyPage`/`getProductsByPageId`/`getProductsByPageUrl`.
- **Aggregation (`aggregate`, v1.0.181; typed overloads v1.0.184).** `aggregate?: IProductsAggregate = { aggregateBy: 'attribute' | 'title', aggregateAttr? }` is passed as a SEPARATE method argument (next to `filter`, NOT as a field inside `IFilterParams`), otherwise the API answers `400 filter.0.property aggregate should not exist`. Without `aggregate` the return is `IProductsResponse` (`items: IProductsEntity[]`, no cast); with `aggregate` it is `IAggregatedProductsResponse = { items: IAggregatedProductGroup[], total }`, where `IAggregatedProductGroup = { attrValue, items: IProductsEntity[], productIds: number[], total }` (response validation is skipped for aggregated calls). `aggregateAttr` is required with `aggregateBy: 'attribute'`.
- **`IFilterParams.ids` (v1.0.181):** `ids?: number[]` — restrict the result to a list of product ids (`getProducts([{ ids: [2954, 2957] }])`).
- **Empty `localizeInfos` on an untranslated locale (v1.0.184).** If an entity is not translated to the requested `langCode`, the Content API returns `localizeInfos: {}` (no title) — read `localizeInfos?.title`. The SDK locale fallback (v1.0.183) fills the title (`en_US`/first available) only when the API returns the FULL language map `{en_US:{…}}`; the empty `{}` case has nothing to fall back to (platform limitation CMS-1167/1168).
- Example filter operator — `conditionMarker: 'eq'`. The value `'equals'` from the old JSDoc is refused by the API with `400 filter.0.conditionMarker must be a valid enum value`.
- **Quick search and `traficLimit` (types clarified in v1.0.157).** `searchProduct` → `IProductsEntity[] | IProductSearchResult[] | IError`, `Pages.searchPage` → `IPagesEntity[] | IPageSearchResult[] | IError`. With `traficLimit: true`, it returns the **raw response of quick search** — short card `IProductSearchResult = { id, title, pageId }` / `IPageSearchResult = { id, title }`, without `attributeValues`, `localizeInfos`, `blocks`. The behavior at runtime has not changed — previously the signature simply lied, and `attributeValues` in traficLimit mode silently came as `undefined`. Narrow down by config or by field:

```ts
const found = await getApi().Products.searchProduct(query);
if (!isError(found) && found.length && 'attributeValues' in found[0]) {
  // IProductsEntity[] — traficLimit is off, all entity fields are available
} else {
  // IProductSearchResult[] — only id/title/pageId; for details go to getProductsByIds
}
```

## ProductStatuses

```ts
getProductStatuses(langCode?): IProductStatusEntity[]
getProductsByStatusMarker(marker, langCode?): IProductStatusEntity
validateMarker(marker): boolean
```

## Search

```ts
globalSearch(query, types?: TContentSearchType[], visibility?: 'all' | 'visible' | 'hidden', offset?, limit?, langCode?, limitPerType?, correct?): IGlobalSearchResponse   // limitPerType? — since v1.0.179; correct? — since v1.0.181: correct typos by the dictionary before searching (API default true; false — search as is)
searchCorrect(query, langCode?, scope?: TSearchCorrectScope | TSearchCorrectScope[]): ISearchCorrectResponse   // since v1.0.181: GET /api/content/search/correct — "did you mean" suggestion; scope since v1.0.187 — enum 'pages'|'products'|'blocks'|'files' (single value or array), a value outside the set → 400
```

Public cross-entity search (`GET /api/content/search`, app-token) — the only method that, in one request, goes **both by names and by attribute values**. The Content API searches only four types: `products`, `pages`, `blocks`, `discounts` (`TContentSearchType`, narrowed to them in v1.0.192 — CMS-1116). Any other requested type is **silently dropped** server-side; an empty or omitted `types` searches all four. `query` is 3–200 characters (shorter → `400 Search query must be at least 3 characters`, longer → `400`). The basis for "one search string for the entire site"; for searching only products, use `Products.searchProduct` (see `/create-search`).

- The response **is grouped by types**, not flat: `{ query, groups: [{ type, items, hasMore }] }`. There is no flat array — `groups.flatMap((g) => g.items)`.
- ⚠️ **`offset`/`limit` — drilldown mode**: the API accepts them only if exactly one available type is passed in `types`, otherwise it responds with `400`. In drilldown mode `limit` ≤ 50 (more → `400 limit must not be greater than 50`) and `offset + limit` ≤ 200 (otherwise `400 Drilldown pagination is capped at 200 results per type`) — both verified live on 1.0.192. Without them, each group returns in full, and the SDK does not substitute anything by default. Pagination of output "across all types at once" is impossible by design: first a general request, then a drilldown by the selected type.
- `visibility` is accepted but the Content API **ignores** it: `'all'`/`'visible'`/`'hidden'` yield the same output (visible records only). Do not rely on this parameter for hiding.
- ⚠️ **`langCode` was added in v1.0.168 and defaults to the language given to `defineOneEntry`.** The search index is **per language**: before 1.0.168 the method sent no language at all, and on a bilingual project a word of the second locale returned an empty group while the same request with the right `langCode` returned a full page. On a multilingual site pass the language of the current page explicitly instead of relying on the client's language (CMS-912).
- The element carries **the context of the match**, not the entity itself: `matchKind` (`'exact' | 'title' | 'attributeName' | 'attributeValue'`), `matchedField`, `fragment` (plain text around the match, without markup — highlight it yourself), `langCode`, plus `parent` for entities without their own page (slide → block, order → storage) and `matchedAttribute`. `attributeValues`, `localizeInfos`, and prices are **not there** — for cards go to `Products.getProductsByIds` by collected `id`.
- `id` — `number | string`: for `workflows` and `attributes` it is string. Do not blindly convert to a number.
- Since v1.0.181 **`searchCorrect(query, langCode?, scope?)`** (`GET /search/correct`) returns `{ query, corrected: string | null, tokens: [{ from, to: string | null, distance?, docFreq?, reason? }] }` — the corrected query (`corrected: null` — nothing to correct) and a per-word breakdown (an uncorrected word carries only `from`/`to` in its token; the other fields are optional). For a "did you mean" hint. Since v1.0.187 `scope` is typed as `TSearchCorrectScope | TSearchCorrectScope[]` (`'pages' | 'products' | 'blocks' | 'files'`, a single value or an array) — a value outside the set is rejected with `400`. Alongside, `globalSearch` has a `correct?` flag: the search runs on the corrected query, and the correction is returned in the response headers (`x-corrected-query`/`x-search-warnings`) — **the SDK does not surface headers (body only), so take the "did you mean" from `searchCorrect`, not from `globalSearch`.**

```ts
const res = await getApi().Search.globalSearch(query, ['products'], 'visible', 0, 20);
if (isError(res)) return [];
const ids = res.groups.flatMap((g) => g.items).map((i) => String(i.id));
const products = ids.length ? await getApi().Products.getProductsByIds(ids.join(',')) : [];
```

## Sitemap

```ts
getSitemap(): string[]
updateSitemap(body: ISitemapQuery): string[]    // body: { baseUrls, … } — baseUrls: Record<langCode, 'https://…/'> REQUIRED (since 1.0.177 in the type too; without it the API generates nothing → 502); url/lastmod/changefreq/priority — deprecated, the API ignores them
```

## Subscriptions ⚠️ require authorization

```ts
subscribe(body: ISubscribe): ICreatedSubscription             // body: { marker } → { id, amount, paymentUrl, status }
cancelSubscription(body: ICancelSubscription): boolean | IError  // body: { marker }
getAllSubscriptions(): ISubscriptionEntity[]                  // ⚠️ v1.0.157: objects, NOT markers; sign-in NOT required (a guest gets the list)
getActiveSubscriptions(): string[]                            // markers of active user subscriptions
recoverSubscriptions(body: ICancelSubscription): ISubscriptionRecover  // { url } — Stripe Billing Portal link; since v1.0.189 (CMS-1112, was boolean)
```

> Module errors come without `pageData` (CMS-1178; in the SDK `IError.pageData` is optional since 1.0.177), and an invalid `marker` (empty, not a string) gives `404 not found`, not `400` — check the marker yourself. `recoverSubscriptions` since v1.0.189 returns `ISubscriptionRecover` (`{ url }`) — the link to the Stripe Billing Portal (CMS-1112 fixed; it used to return `boolean` and dropped the link).
>
> A subscription's `paymentUrl` is `string | null` since v1.0.179: a fresh session has no link yet. Check `if (res.paymentUrl)` before redirecting.

Paid subscriptions. `subscribe` returns `paymentUrl` for redirect to payment (like `createSession` for orders). Skills: `/create-subscription`.

> ⚠️ **Breaking (v1.0.157):** `getAllSubscriptions` returns `ISubscriptionEntity[]`, not `string[]` — the old signature was taken from swagger and never matched the data (with `validation.enabled` the method failed with `expected string, received object`). Fields: `{ id, identifier, localizeInfos, productIds, periodInDays, paymentAccountId, isUsed }` — the plan name is taken from `localizeInfos.title`, the marker from `identifier`. Code on markers: `subs.map((s) => s.identifier)`. `getActiveSubscriptions` has not changed (`string[]`).
>
> ⚠️ **Breaking (v1.0.157):** `cancelSubscription` / `recoverSubscriptions` no longer respond `true` on API error — with `isShell: true` (default) it returns `IError`. Check only with strict `if (result === true)`: the error object is also truthy.

## UserActivity

```ts
trackUserActivity(body: ITrackActivity): boolean | IError   // works for user AND guest (x-guest-id)
```

`ITrackActivity = { type: TUserActivityType, productId?, pageId?, categoryId?, query?, meta? }`. `TUserActivityType` = `'product_view' | 'page_view' | 'category_view' | 'search' | 'product_add_to_cart' | 'product_remove_from_cart' | 'product_add_to_wishlist' | 'product_remove_from_wishlist' | 'product_purchase' | 'product_rating'`. These events feed the recommendations Blocks (recently-viewed, personal-recommendations, trending).

> ⚠️ **Before v1.0.172 `trackUserActivity` answered `true` to any error** — a wrong `type`, a `query` over 255 characters, a permission refusal: the event was lost while the code considered it recorded. Since 1.0.172 — `true` on success (`204`), `IError` on refusal (thrown with `isShell: false`). Check strictly: `if (result === true)`.

## UserGroups

```ts
getUserGroups(langCode?): IUserGroupEntity[]                       // flat list, nesting included
getRootUserGroups(langCode?): IUserGroupEntity[]                   // only parentId === null
getUserGroupById(id, langCode?): IUserGroupEntity
getUserGroupByMarker(marker, langCode?): IUserGroupEntity
getChildUserGroupsByMarker(marker, langCode?): IUserGroupEntity[]  // [] when the group has no children
```

New module in v1.0.167. Groups form a tree and decide what a visitor may see; they are created and nested in the admin panel, the SDK only reads them. Every project has at least the guest group.

Three things that bite:

- **`childrenCount` is a string**, not a number — the API sends `"0"`. Convert before comparing: `Number(group.childrenCount) > 0`.
- **Walk the tree with `getChildUserGroupsByMarker`**, not through `parentId`. The parent link is in the object, but the children are what you read — same shape as `Menus`.
- **A group carries no member data.** There is no member count and no user list here; membership lives on the user object.

`IUserGroupEntity = { id, depth, parentId, localizeInfos, isVisible, childrenCount, identifier, isSync, attributeValues, version? }`. `version` is not sent by every project.

## Users ⚠️ require authorization

```ts
getUser(langCode?): IUserEntity   // since v1.0.177: response in the call's langCode, state — as saved
updateUser(body: IUserBody, langCode?): boolean   // formData: FormDataType | FormDataType[] — since v1.0.175; since 1.0.177 the formData wrapper is by body.langCode; since 1.0.188 IUserBody has currentPassword?/code?
archiveUser(): boolean
deleteUser(): boolean
addFCMToken(token): boolean
deleteFCMToken(token): boolean   // ⚠️ before v1.0.177 token went into the path as is: '../account' → DELETE /users/me/account (user deletion)
getUsersByVectorSearch(body: IUsersVectorSearch, langCode?, offset?, limit?): IVectorSearchResponse<IUsersResponse>   // semantic search for users

// Cart — works for user OR guest (x-guest-id)
getCart(): ICartResponse                       // { items: [{ productId, qty, addedAt? }], total }
setCart(body: ICartSet): ICartResponse         // full replacement: { items }
addCartItem(body: ICartAddItem): ICartResponse // { productId, qty } — add / update qty
removeCartItem(productId): ICartResponse

// Wishlist — works for user OR guest (x-guest-id)
getWishlist(): IWishlistResponse               // { items: [{ productId, addedAt? }], total }
setWishlist(body: IWishlistSet): IWishlistResponse
addWishlistItem(body: IWishlistAddItem): IWishlistResponse  // { productId }
removeWishlistItem(productId): IWishlistResponse
```

> ⚠️ **Since v1.0.188 changing the password (via `authData`) or `notificationData.email` in `updateUser` requires `currentPassword` OR `code`.** Without them the API answers `400 "Changing the password or notificationData.email requires a valid currentPassword or code"`. `IUserBody` gained `currentPassword?: string` and `code?: string` (`code` comes from `AuthProvider.generateCode`). Changing only `formData`/`state` does not require them.

> ⚠️ **Before v1.0.177 values in Users paths were not escaped:** `deleteFCMToken('../account')` deleted the account, `'..'` or `removeCartItem('../..')` archived it. On the old SDK never pass external values into these methods without validation (`/^[A-Za-z0-9_:-]+$/` for the token, an integer for `productId`).
>
> The user's `state` before v1.0.177 was distorted on read (maps `{ en_US: … }` were collapsed, `{ type, value }` was zeroed out, and `{ attributes: { x: 's' } }` crashed `getUser` with a `TypeError`) — do not store such shapes in `state` on the old SDK. A cart without sign-in and without a `guestId` answers `201` but saves nothing (CMS-1181) — on the server always pass `guestId`. `qty`/`productId` larger than int4 → `500` (CMS-1155). A profile in a language without translation comes with `formData: []` (CMS-1156).

> `IUserEntity.total` removed in v1.0.177: it was a service counter of the platform (always `"1"`), the platform no longer sends it (CMS-1088). The same for a single form, discount, collection row, and page (CMS-1095).
>
> Cart/Wishlist are stored on the OneEntry server and synchronized between devices/sessions. For anonymous visitors, a guest id is needed (see `.claude/rules/sdk-init.md`). Skills: `/create-cart-manager`, `/create-favorites`.

## WebSocket

```ts
connect(): Socket<IWsServerEvents>   // payload 'notification' — IWsNotification (since v1.0.177)
```

> Without sign-in the socket is a **guest**: it connects but receives only "for everyone" broadcasts. Personal notifications — only after `AuthProvider.auth`. Each `connect()` opens a separate connection — keep one socket per client.
>
> ⚠️ **Before v1.0.177 personal notifications reached no one:** the SDK did not send `x-device-metadata`, and without it the platform registers the socket as a guest even with a valid token; after a token refresh, reconnection went with the old one; a path in the project URL (`https://host/prefix`) turned into a namespace — `Invalid namespace`. In the browser the platform does not yet read the `auth` handshake, and the browser does not send WebSocket headers — so in the browser the socket stays a guest until CMS-1197 is fixed. After `logout` the socket does not close itself (CMS-1197) — call `socket.disconnect()`.

> v1.0.160: `socket.io-client` (~41 KB) loads **on the first `connect()`**, not together with the SDK. The signature is synchronous and `Socket` is returned immediately: `on`, `emit`, `disconnect` accumulate and play on the real socket at the moment of its creation — before the connection can deliver anything, so events are not lost. `id` (`undefined`) and `connected` (`false`) are read correctly — for a freshly created socket they are the same. Before v1.0.177, until the chunk loaded, `listeners()`, `emitWithAck` (returned a non-Promise), `socket.io.on`, `volatile`, assignments (`socket.auth = …`) did not work, and `JSON.stringify(socket)` or logging the socket before the load broke the queue playback — handlers were lost. Since 1.0.177 all this works, and a chunk-load failure arrives in `connect_error`.

## Templates

```ts
getAllTemplates(langCode?): Record<BlockType, ITemplateEntity[]>   // grouped by block type
getTemplateByType(type: BlockType, langCode?): ITemplateEntity[]
getTemplateByMarker(marker, langCode?): ITemplateEntity
```

Templates define the structure of entities (what attributes a page/block/product has). They are rarely needed in site code — attributes come already unpacked in `attributeValues`. Useful when you need to render a form by schema or know the composition of attributes before requesting data.

## TemplatePreviews

```ts
getTemplatePreviews(langCode?): ITemplatesPreviewEntity[]
getTemplatePreviewByMarker(marker, langCode?): ITemplatesPreviewEntity
```

## GeneralTypes

```ts
getAllTypes(): IGeneralTypesEntity[]
```

Reference of entity types in the project (`forPage`, `forProduct`, `forBlock`, …). Needed in admin scenarios — see `admin-api.md`.

## IntegrationCollections

```ts
// reading
getICollections(langCode?, userQuery?: ICollectionsListQuery): ICollectionEntity[]   // { limit?, offset? } — default 30 / 0
getICollectionById(id, langCode?): ICollectionEntity
getICollectionRowsById(id, langCode?, userQuery?: ICollectionQuery): ICollectionRowsResponce   // { limit?, offset?, entityType?, entityId? }
getICollectionRowsByMarker(marker, langCode?, userQuery?: ICollectionQuery): ICollectionRowsResponce   // userQuery — since v1.0.177; without it only the first 30 rows
getICollectionRowByMarkerAndId(marker, id, langCode?): ICollectionRow

// writing
createICollectionRow(marker, body: ICollectionFormObject, langCode?): ICollectionRow
updateICollectionRow(marker, id, body: { formIdentifier, formData }, langCode?): ICollectionRow
deleteICollectionRowByMarkerAndId(marker, id): boolean   // no row → IError 404 Row not found, not false

// marker validation
validateICollectionMarker(marker): ICollectionIsValid
```

The only content module with full CRUD — use it if the project stores data in OneEntry collections. The body of the record (`{ formIdentifier, formData }`) is structured like in `FormData`.

> v1.0.173: `ICollectionFormObject.formData` is `ICollectionFormData[] | Record<string, ICollectionFormData[]>`: a flat array `[{ marker, type, value }]` (the way the platform stores the row) compiles without a cast, as does an object keyed by language. All fields of `ICollectionQuery` are optional, and `getICollections` takes only `ICollectionsListQuery` (`limit`, `offset`) — the collection list has no entity filter. Before 1.0.173 `{ limit, offset }` did not compile.
>
> v1.0.157: in `ICollectionRow` `langCode` and `formIdentifier` have been declared (`formIdentifier` comes on update) — the API always returned them, but with `validation.enabled` they were cut from the response.
>
> **v1.0.177:** ids in paths are escaped (before 1.0.177 `getICollectionById('1/rows')` returned rows); `ICollectionFormData.value` is `string | number | null`: `integer`/`float` fields come as numbers, a non-numeric value as `null`; the `formData` of a created/updated row is an array even when the body has a different language key.
>
> `updateICollectionRow` **replaces `formData` entirely** — fields missing from the body are removed. Pass all of the row's fields. The platform does not validate the body (CMS-1164): a non-existent form, fields outside the form, text in `float`, and `formData: null` are accepted — check it yourself. The row is stored under the language key from the `formData` body, not under the call's `langCode`. The `entityType`/`entityId` filter works only as a pair (CMS-1165).
>
> `validateICollectionMarker` answers with an object `{ valid }`: `valid: true` = a collection with that marker **exists**. Platform builds before 2026-10-29 answered the opposite (CMS-1069) — on them check existence through `getICollections()`. Details — `product-statuses.md`.

## System

```ts
getApiStat(): IApiStatEntry[]  // API requests per day: [{ '2026-10-25': 17280 }, …] — typed since v1.0.173, unknown before
test404(): unknown             // @deprecated v1.0.177 — the endpoint was removed by the platform, answers 404 Cannot GET
test500(): unknown             // @deprecated v1.0.177 — the endpoint was removed by the platform, answers 404, not 500
```

Service module. Do not use `test404`/`test500`: the platform removed these endpoints (CMS-1056). Check your error handling on a real failure, for example on a non-existent marker. `getApiStat` without an app token answers `401`.

## Top-level utilities timeInterval (v1.0.156)

Imported directly from the package, not through modules. Pure functions — without requests and mutations.

```ts
import {
  expandAttributeTimeIntervals, // (attr, { from, to }) → TimeIntervalPair[]  — the entire timeInterval attribute
  expandTimeIntervals,          // (schedule, { from, to }) → TimeIntervalPair[] — one schedule
  isTimeIntervalAttribute,      // (attr) → attr is ITimeIntervalAttributeValue — type-guard
} from 'oneentry';
```

- `expandAttributeTimeIntervals(attr, window)` — expands the **entire** `timeInterval` attribute
  of the entity (`page.attributeValues.interval` etc.): traverses groups and schedules, merges slots.
  Non-timeInterval attribute → `[]` (safe without checking `type`).
- `expandTimeIntervals(schedule, window)` — expands **one** schedule. Accepts both types:
  schedules of entities (`attributeValues[marker].value[].values[]`) and **forms**
  (`attributes[].localizeInfos.intervals[]`, already typed — main case).
- `TimeIntervalPair = [startISO, endISO]` (UTC). The window `ITimeIntervalWindow = { from, to }`.
  Also exported are `ITimeIntervalAttributeValue`, `ITimeIntervalGroup`,
  `ITimeIntervalEntitySchedule`, `ITimeIntervalSchedule`, `IAttributeValue`.

> ⚠️ **Breaking (v1.0.156):** the computed field `timeIntervals` is no longer added to responses
> (materialized a year of slots and inflated the cache). Public `Module._addTimeIntervalsToSchedules`
> / `_addTimeIntervalsToFormSchedules` have also been removed. Migrate to `expandAttributeTimeIntervals` / `expandTimeIntervals`
> with the required window. The raw schedule (`dates`/`range`, `times`/`intervals`, `inEveryWeek`, `inEveryMonth`)
> has not changed. See `.claude/rules/attribute-values.md`, `/create-checkout`.
