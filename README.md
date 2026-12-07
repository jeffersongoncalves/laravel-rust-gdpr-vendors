![Laravel Rust GDPR Vendors](banners/laravel-rust-gdpr-vendors.png)

# Laravel Rust GDPR Vendors

[![Release](https://img.shields.io/github/v/release/jeffersongoncalves/laravel-rust-gdpr-vendors?style=flat-square)](https://github.com/jeffersongoncalves/laravel-rust-gdpr-vendors/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/jeffersongoncalves/laravel-rust-gdpr-vendors/tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/jeffersongoncalves/laravel-rust-gdpr-vendors/actions/workflows/tests.yml)
[![License](https://img.shields.io/github/license/jeffersongoncalves/laravel-rust-gdpr-vendors?style=flat-square)](LICENSE.md)

A register of the third parties you share personal data with, for the EU General Data Protection Regulation (GDPR), for [Laravel for Rust](https://laravel.com/rust).

Rust port of [jeffersongoncalves/laravel-gdpr-vendors](https://github.com/jeffersongoncalves/laravel-gdpr-vendors).

A controller may only use processors that give sufficient guarantees, under a contract covering Art. 28(3). For each vendor you record:

- its **role**: processor (Art. 4(8)), independent controller (Art. 4(7)) or joint controller (Art. 26);
- a **risk tier**, which sets how often the vendor must be reviewed;
- the **data processing agreement** (DPA): when it was signed and when it expires, plus a checklist of what Art. 28(3) requires;
- where the vendor is, and the **transfer mechanism** (Chapter V) when it is outside the EEA;
- when the relationship **ended**, and whether the data was deleted or returned (Art. 28(3)(g)).

Each vendor then tells you what it still owes.

> This package gives you tooling. It does not make you compliant on its own. Your agreements need legal review.

> Laravel for Rust is in beta (0.x). This crate follows it and may break with it until 1.0.

## Installation

```toml
[dependencies]
laravel-rust-gdpr-vendors = { git = "https://github.com/jeffersongoncalves/laravel-rust-gdpr-vendors" }
```

```rust
use laravel_rust_gdpr_vendors::GdprVendorsServiceProvider;

.with_providers(|providers| {
    providers.add(GdprVendorsServiceProvider::default());
})
```

The provider registers the `gdpr_vendors` migration and the `gdpr:vendors` command.

## Configuration

The DPA checklist, the review intervals and the countries needing no transfer mechanism live in `VendorsConfig`:

```rust
use laravel_rust_gdpr_vendors::{GdprVendorsServiceProvider, VendorsConfig};

providers.add(GdprVendorsServiceProvider(VendorsConfig {
    dpa_checklist: vec![("instructions".into(), "Documented instructions (Art. 28(3)(a))".into())],
    ..VendorsConfig::default()
}));
```

The default checklist follows Art. 28: documented instructions, confidentiality, security measures (Art. 32), sub-processors, help with data subject requests, help with security, breach notification and DPIAs, transfers outside the EEA, deletion at the end of the services and audits. `eea` defaults to the 30 EEA countries (`EEA`); new vendors default to `IE`. Reviews are due every 12 months for high risk, 24 for medium and 36 for low.

## Usage

```rust
use std::collections::BTreeMap;
use laravel::db::Json;
use laravel::model::create;
use laravel_rust_gdpr_vendors::{TransferMechanism, Vendor, VendorRisk, VendorRole};

let mut stripe = create!(Vendor {
    name: "Stripe",
    role: VendorRole::Processor,
    services: "Card payments",
    data_categories: Json(vec!["name".to_owned(), "email".to_owned()]),
    country: "US",
    transfer_mechanism: TransferMechanism::StandardClauses,
    risk: VendorRisk::High,
    dpa_signed_at: "2026-01-10".parse::<laravel::time::civil::Date>()?,
    dpa_checklist: Json(BTreeMap::from([("instructions".to_owned(), true)])),
})
.await?;

stripe.issues();                  // [VendorIssue::AgreementIncomplete, ...]
stripe.missing_checklist_items(); // ["confidentiality", "security_measures", ...]
stripe.next_review_at();          // reviewed_at (or created_at) + interval for its risk
stripe.mark_reviewed().await?;

stripe.terminate().await?;        // contract ended
stripe.confirm_data_returned().await?;

Vendor::active().await?;          // not terminated, by name
```

### Issues

| Issue | When |
|---|---|
| `agreement_missing` | a processor or joint controller has no signed DPA |
| `agreement_expired` | `dpa_expires_at` has passed |
| `agreement_incomplete` | the DPA misses a checklist item |
| `transfer_mechanism_missing` | `country` is outside the EEA and there is no `transfer_mechanism` |
| `review_due` | the last review is older than the interval for its risk tier |
| `data_return_pending` | the vendor was terminated and the data deletion or return is not confirmed |

An independent controller (a tax authority, a bank that receives a payment) needs no DPA. After `terminate()`, only `data_return_pending` applies. `VendorIssue::description()` gives the text.

### Transfer mechanisms

`TransferMechanism` mirrors Chapter V: `adequacy` (Art. 45, e.g. the EU-US Data Privacy Framework), `standard_clauses` (Art. 46(2)(c)), `binding_corporate_rules` (Art. 47), `codes_certification` (Art. 46(2)(e) and (f)), `ad_hoc_clauses` (Art. 46(3)(a)), `administrative_arrangements` (Art. 46(3)(b)) and `derogation` (Art. 49).

## Report

```bash
cargo run -- gdpr:vendors             # every vendor, its next review and its issues
cargo run -- gdpr:vendors --issues    # only those with issues
cargo run -- gdpr:vendors --json
```

`report(only_issues)` returns the same rows in code.

Differences from the PHP package: the table name is fixed (`gdpr_vendors`), and the checklist and review intervals are set in code instead of a config file.

## Testing

```bash
cargo test
```

On Windows, run the database tests in Docker (`rust:1`); SQLite paths on `D:\` trip the test database.

## License

The MIT License (MIT). See [LICENSE](LICENSE.md).
