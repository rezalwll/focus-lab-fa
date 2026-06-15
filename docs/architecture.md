# Architecture

The lab keeps scoring, dates, persistence, ranking, and summaries in framework-independent modules. React owns rendering and browser effects only. Local data is versioned so a future migration can reject or transform incompatible state.

The product stays intentionally local-first: there is no account, analytics endpoint, or hidden network dependency.
