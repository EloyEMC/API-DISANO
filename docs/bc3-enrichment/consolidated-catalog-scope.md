# Consolidated catalog: production change scope

Both snapshots contain the same 8,717 product keys and 48 columns. There are no inserts or deletes. The proposed change affects 6,553 distinct products and 40,763 field values.

| Field group | Changed values |
| --- | ---: |
| Six short/long BC3 description fields (ES, CA, GL; 6,491 each) | 38,946 |
| First and second discounts (502 each) | 1,004 |
| Net / special net (494 / 111) | 605 |
| Datasheet URL | 200 |
| DESCRIPCION / descripcion_corta (3 / 5) | 8 |

Private before/after field manifest SHA-256: `ed49eb3a4212ead85a2bcb7d1b74d7bd6c4ab3815fb3e097990033d18d26bc6e`.

This review covers the scope, not the private data itself. This PR does not apply data. Revalidate each before-value, use the applicable approved write procedure, stop on drift, and reconcile all changed and unchanged fields. Do not restore the full dump over production. The separate 10-product pilot overlaps this scope and must not be counted twice. Pricing and tariff fields must not be submitted to an endpoint that does not support them.
