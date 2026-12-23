# Pilot: fill missing Catalan and Galician BC3 descriptions

Target: `EloyEMC/API-DISANO`.

## Scope

- Fill 40 empty fields across 10 active products. Codes: 1126001957, 11260019573000, 13291300, 13291500, 13291700, 13292000, 13292100, 13296200, 13296300, 13296400.
- Include only the Catalan and Galician short and long descriptions. Preserve existing Spanish, any non-empty text, tariffs, prices, links and all other products.
- The 40 texts are not included in this public repository. Private operator-reviewed payload SHA-256 `dc66b8a07f161320aac0de3d11c16ad5e0b378c02be26f2438779998597639c9`. The complete production request also requires the repository, PR number and exact head SHA supplied by the approved pull request. The payload digest is evidence, not API approval.

## Verification

- Read-only production query: 6,988 active products; all 10 pilot references had all four localized fields empty.
- Read-only DEV source: SQLite quick_check passed; all 40 values are nonblank and match the verified source exactly.
- Pending: recheck the preimages just before the production preview; require exactly the documented 10 codes and 40 changes; stop if any previous value is non-empty or any out-of-scope change appears. Use the existing approval gate, then reconcile the exact results by reading them back.
- No production preview, approval or apply was performed. No public BC3 export regeneration.
