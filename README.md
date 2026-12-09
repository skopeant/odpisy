# Alma Odpisy – Weeding

[Česky](README.cs.md) | **English**

**Version: 1.1.0 (pending PSB verification).**

An Ex Libris Alma Cloud App for controlled physical item withdrawal in three phases. It supports multiple libraries with independent location and sequence configurations, fixed itemized sets, audit metadata, job monitoring, printing and CSV export.

## Workflow

1. **Weeding** – select library and original location; discover items with work order `WdrWO` and a non-empty Statistics Note 2; require an allowed reason, an empty weeding number and an empty weeding date. Create a fixed `ITEMIZED` set per reason; execute a controlled Alma batch job to assign the number/date.
2. **Mark as withdrawn** – convert the work order from `WdrWO` to `DlWO` via a batch job on the original set, using the configured department.
3. **Move** – use a separate batch job to change only the permanent location while retaining weeding number and date.
4. **History** – see job phases, errors and completed work, filter by library, original location, reason or weeding date, and generate printable weeding lists and CSV files.

Membership and relevant item data are verified before and after writes. The app **does not automatically repeat** uncertain job submissions. The job monitor uses red/green backgrounds for failed/successful outcomes.

## What's new in 1.1.0

- New weeding batches include only items with neither a weeding number nor a weeding date; other items are excluded from the list, reason counts, print, CSV and new set.
- Close a failed attempt while retaining diagnostics, then process the same collection again. Optionally delete an unchanged failed set after membership, item-state and Monitor Jobs checks. No Alma job or physical item is deleted.
- Reopen a retained failed set, retry safely, or adopt verified manual recovery. A partially processed set is never retried automatically in its entirety.
- Explicit handling of errors 402222 and 4022150, preserved uncertain-POST safety guard, job monitoring, downloadable diagnostics.
- Sequence names are configured as before, without additional attestation. A failed attempt can be diagnosed, closed or safely retried after correcting the configuration.
- New UI strings in Czech and English. Existing M18 XML templates are unchanged.

**Pending PSB verification.** Full build and live Alma write tests are still required. See [release and test checklist](RELEASE-1.1.0.md).

## Permissions

Cloud App REST calls use the logged-in Alma user's privileges. A personal Alma API key is **not** embedded.

- **Configuration:** `General System Administrator` can access the app's configuration page.
- **Alma Change Physical Items Information job:** Alma lists `Repository Manager`, `Repository Administrator`, `Physical Inventory Operator` and `Physical Inventory Operator - Limited` with institution-level scope. This is **not a verified minimum for the entire app**; creating, reading and updating sets may impose additional permission requirements.
- **Optional acquisition-method enrichment:** PO Line lookups may require acquisition permissions, and are **disabled by default** to reduce API requests.

The minimum staff-role combination is not conclusively established. Both successful and unsuccessful user tests have been observed in PSB.

## Configuration and operation

Configure library-to-sequence, original-to-target-location mappings and work order departments. There is **no hard-coded library count**. In History the weeding date comes from set metadata; if not provided, the creation date of the set is the fallback. Filtering does not fetch all individual items.

After preparing the local Ex Libris Cloud App CLI environment:

```sh
npm ci
npm run test:workflow
eca build
eca start
```

An earlier RC3 was successfully built and started by the maintainer. Version 1.1.0 requires its own build and functional verification in PSB.

## Publishing and support

See [1.1.0 release and test checklist](RELEASE-1.1.0.md) and [changelog](CHANGELOG.md).

Support/issues: https://github.com/skopeant/odpisy/issues

MIT License.
