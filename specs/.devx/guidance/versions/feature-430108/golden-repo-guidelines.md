# Golden Repo guidelines — E2E-001: Model selection change from A to B rebuilds the device's current denomination split from model B's run, with no gap, no staleness removal, tenant isolation and accessible display (feature 430108)

Built from the Golden Repo documents retrieved for this feature. Each point below is copied by code from the
section it cites (prose is verbatim; a summary of a structured section passed a strict check). The GR ids
are the ones specs.md uses.

## Extracted Guidance

- GR-001. Scope — Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-005. Values — Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 _(`products/cash-intelligence/architecture/api-contract.md` — 2b. ci-service API contract)_
- GR-002. **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-003. No scope rows means no data. _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_
- GR-007. R1 has one model per family, so the newest run is the selected model's; a model-selection change (R2) must rebuild the split from the newly selected model's run. _(`products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-008. The split therefore never disappears for a stale run. _(`products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-009. A current run older than `forecast_stale_days` raises the stale-forecast alarm. _(`products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-015. **Current forecast**: for a device on a business day, the latest succeeded run of the model selected for the device's family on that day (and, for ATMs, of the device type's partition). _(`products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-016. Freshness monitor — Hourly — Oldest `feed_checkpoint.source_watermark_at` per feed (every partition, parked tenants included) and `last_success_at`; age of each current forecast run — Alarm when a feed falls behind (before iQ's Kafka retention is reached, §16 Q3); stale-forecast alarm past `forecast_stale_days` _(`products/cash-intelligence/data/data-processing-flow.md` — 3.2 Data processing flow)_
- GR-010. **Current denomination split**: `device_forecast_denom_current` holds the denomination rows of each device's current run (the current forecast's run: the selected model's) and is overwritten when a newer run of that model succeeds for the device (a small, unpartitioned table). _(`products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-011. fcst.model_selection(tenant_id, device_family VARCHAR(8), model_id, effective_from DATE, PRIMARY KEY (tenant_id, device_family, effective_from)) _(`products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-012. fcst.device_forecast_denom_current (tenant_id, device_id, forecast_date, denomination_id, run_id, dispense_count, deposit_count INT, PRIMARY KEY (tenant_id, device_id, forecast_date, denomination_id)) _(`products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-013. fcst.run (run_id BIGINT PK, tenant_id, model_id, _(`products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-014. fcst.device_forecast_denom (tenant_id, run_month DATE, run_id, device_id, forecast_date, denomination_id, dispense_count, deposit_count INT, amount_residual DECIMAL(19,4) NULL, _(`products/cash-intelligence/data/forecasting.md` — 9.1 Model registry and runs)_
- GR-004. **Isolation test.** Crossroads' isolation harness runs against CI's BFF before go-live: every endpoint replayed with a second tenant's claims returns zero rows and zero bytes. _(`products/cash-intelligence/architecture/identity-and-access.md` — 5. Audit session creation and validation failures in audit.auditlog once the tenant is re…)_

## Not carried by this file

Only statements the code check could verify are listed. Detail that is not here, such as full schemas, screen
styling and conventions the retrieval did not select, is in the documents below; read them before
assuming a convention is absent.

- `products/cash-intelligence/architecture/api-contract.md`
- `products/cash-intelligence/architecture/identity-and-access.md`
- `products/cash-intelligence/data/data-processing-flow.md`
- `products/cash-intelligence/data/forecasting.md`
