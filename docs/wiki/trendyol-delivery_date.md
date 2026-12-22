# Teslimat Tarihi ve Kargo Süresi

Retrieves the estimated delivery date range, shipping/cargo details and fast-delivery options for a specific product listing. The endpoint was updated to **v2**: the response is now a flat, UI-oriented object (shipping badge, localized date texts, delivery-at-door info) with a separate `otherListings` array containing the per-listing delivery windows.

## Endpoint

```
GET https://apigw.trendyol.com/discovery-storefront-trproductgw-service/api/delivery-date-content/v2/delivery-date/{contentId}/itemNumber/{itemNumber}
```

> Note: the old non-versioned path `/api/delivery-date-content/delivery-date/{contentId}/itemNumber/{itemNumber}` now returns `404 Cannot GET`.

## Path Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `contentId` | number | Yes | The unique product identifier (e.g. `746559802`). |
| `itemNumber` | number | Yes | The item number of the specific merchant listing (e.g. `982831250`). |

## Query Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `winnerListingId` | string | NO | The winning listing id (e.g. `130225b2c2baaf9a95edd65ee167a1c3`). Typically the currently displayed merchant listing; selects which listing the `shipping`, `estimated` and `atDoor` blocks describe. |
| `channelId` | number | NO | The sales channel identifier. Use `1` for the web channel. |
| `userCityId` | number | NO | The user's city ID (e.g. `133` for Istanbul). |
| `userDistrictId` | number | NO | The user's town/district ID (e.g. `1140`). |
| `locationSource` | string | NO | Source of the user location info (e.g. `localStorage`). When the location parameters are supplied, the response can include location-dependent extras such as `atDoor.cargoLogo`. |

## Request Headers

Tested successfully with plain `requests` using the same header set as other storefront endpoints (see [`review_read.md`](trendyol-review_read) for the full list). The `Cookie` must include `countryCode=TR`.

## Response

Top-level wrapper: `{ "isSuccess", "statusCode", "result" }`. The `result` object contains:

- **`timeZone`** - string, e.g. `Europe/Istanbul`.

- **`listingId`** - string; the listing id the response describes (matches `winnerListingId` when supplied).

- **`shipping`** - shipping info for the listing:
    - `variant` - shipping variant, e.g. `tomorrow-shipping`.
    - `i18nKey` - translation key for the variant, e.g. `delivery-options.tomorrow-shipping`.
    - `cutoffAt` - ISO-8601 UTC timestamp of the order cutoff (e.g. `2026-12-22T21:00:00.000Z`).

- **`estimated`** - estimated delivery date range as localized text:
    - `dateText` - e.g. `23 - 25 Aralık`.

- **`badge`** - shipment badge (can be `null`):
    - `stampType` - e.g. `tomorrowShipment`.

- **`atDoor`** - delivery-at-door estimate:
    - `i18nKey` - e.g. `estimated-delivery-date-format`.
    - `dateText` - localized date, e.g. `25 Aralık Cuma`.
    - `cargoLogo` - optional cargo company logo URL (returned when location params are sent).

- **`otherListings`** - array of delivery entries, one per listing/merchant. Each entry has:
    - `listingId` - the merchant listing id this entry belongs to.
    - `agreedDeliveryDays` - agreed delivery deadline in days.
    - `isLocalDelivery` - whether local delivery is available.
    - `deliveryStartDate` / `deliveryEndDate` - ISO-8601 delivery window (inclusive).
    - `fastDeliveryOptions` - array of `{ type, dailyCutoffHour }` (e.g. `TOMORROW_SHIPPING`).
    - `cargoRemainingDays` - days until cargo handoff.
    - `rushDeliveryDuration` - rush delivery duration in hours (e.g. `24`).

- **`sameDayDelivery`** - same-day delivery info, or `null` when unavailable.

- **`isLocalDelivery`** - boolean; whether local delivery is available for the selected listing.

> Fields from the old v1 response (`deliveryTimeZone`, `deliveryDates`, `cargoStartDate`, `cargoCompanies`, `campaignId`, `shipmentAddressId`) are no longer returned. Note that per-listing entries no longer contain `cargoStartDate` / `cargoCompanies`; cargo information is now represented by `shipping` and optional `atDoor.cargoLogo`.

## Example

**Request:**

```
GET https://apigw.trendyol.com/discovery-storefront-trproductgw-service/api/delivery-date-content/v2/delivery-date/746559802/itemNumber/982831250?winnerListingId=130225b2c2baaf9a95edd65ee167a1c3&channelId=1&userCityId=133&userDistrictId=1140&locationSource=localStorage
```

**Response (excerpt):**

``` json
{
  "isSuccess": true,
  "statusCode": 200,
  "result": {
    "timeZone": "Europe/Istanbul",
    "listingId": "130225b2c2baaf9a95edd65ee167a1c3",
    "shipping": {
      "variant": "tomorrow-shipping",
      "i18nKey": "delivery-options.tomorrow-shipping",
      "cutoffAt": "2026-12-22T21:00:00.000Z"
    },
    "estimated": {
      "dateText": "23 - 25 Aralık"
    },
    "badge": {
      "stampType": "tomorrowShipment"
    },
    "atDoor": {
      "i18nKey": "estimated-delivery-date-format",
      "dateText": "25 Aralık Cuma",
      "cargoLogo": "https://cdn.dsmcdn.com/indexing-sticker-stamp/venus/95459c58-342b-4f21-b83e-fd3a3c8b94d6.png"
    },
    "otherListings": [
      {
        "listingId": "130225b2c2baaf9a95edd65ee167a1c3",
        "agreedDeliveryDays": 0,
        "isLocalDelivery": true,
        "deliveryStartDate": "2026-12-23T23:56:35",
        "deliveryEndDate": "2026-12-25T23:56:35",
        "fastDeliveryOptions": [{ "type": "TOMORROW_SHIPPING", "dailyCutoffHour": "00:00" }],
        "cargoRemainingDays": 1,
        "rushDeliveryDuration": 24
      },
      {
        "listingId": "1cdbcd71634a907cd6625f1361a975ad",
        "agreedDeliveryDays": 0,
        "isLocalDelivery": true,
        "deliveryStartDate": "2026-12-23T23:56:35",
        "deliveryEndDate": "2026-12-25T23:56:35",
        "fastDeliveryOptions": [{ "type": "TOMORROW_SHIPPING", "dailyCutoffHour": "00:00" }],
        "cargoRemainingDays": 1,
        "rushDeliveryDuration": 24
      }
    ],
    "sameDayDelivery": null,
    "isLocalDelivery": true
  }
}
```
