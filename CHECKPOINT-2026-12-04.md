# Day 001 checkpoint — 2026-12-04

## Data
- 800 stocks; 1,234,949 original transaction records; 1,117,138 core records.
- Source archive SHA-256 recorded in RAW_DATA_MANIFEST; full original archive retained privately on the user's machine.
- Public archive intentionally excludes original tick/quote/daily source files, individual event/quote windows, reconstructed count arrays, and detailed price paths.

## Model research (exploratory, single day)
1. Trade sizes: geometric vs mixture; directional size heterogeneity.
2. Arrival model: homogeneous/rolling Poisson, negative binomial, dynamic count; overdispersion and clustering.
3. Frequency × mark-size decomposition; five-second unusual event studies, price impact and half-life.
4. Dynamic propagator, market/industry factors, nonlinear responses and institutional cross-section.
5. Hierarchical pooling and intraday characteristic portfolios (quote midpoint vs transaction-price divergence, no proven tradability).
6. Joint midpoint/transaction state-space: 687 quality-passing fitted stocks; 465 selected the two-flow candidate; most transient half-life estimates below temporal resolution.
7. Latest sequential count-price model: 687 quality-passing stocks, 275 selected price-to-intensity feedback in validation. Held-out count feedback did not improve typical stock; price surprise decomposition conditionally reconciles signed net volume exactly. Its forecast median R² vs last midpoint was 0.0539, versus 0.0882 for prior selected price model. This is a negative result for added complexity, not standalone evidence of causality.

## Next
Collect further authorized trading dates and a point-in-time universe, then examine stable cross-day feedback, common factor exposures, quote timing and measurement error. Do not infer permanent price or trade-level investor identity from model estimates. Public research outputs include both improvements and model failures.
