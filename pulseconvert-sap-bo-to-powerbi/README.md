# PulseConvert for SAP BusinessObjects to Power BI

**PulseConvert for SAP BusinessObjects to Power BI** (by Office Solution AI Labs) is an enterprise BI modernization plugin for Claude. It connects to the `sap-bo-to-powerbi` MCP server to help architects evaluate SAP BusinessObjects Webi documents and `.unv`/`.unx` Universes, score migration complexity across contexts and SAP BW sources, map `@Prompt`/`@Select` and merged dimensions to Power BI DAX, and book architecture consultations.

## Key Capabilities

- **Capabilities & Scope Discovery (`discover_sap_bo_capabilities`)**: Review automated conversion capabilities for SAP BusinessObjects Webi documents, Universes (`.unv`/`.unx`), multi-source models, and `@functions`.
- **Webi & Universe Complexity Scoring (`score_webi_universe_migration`)**: Calculate complexity points, automation feasibility, sprint estimates, and semantic architecture for migrating Webi documents and Universes to Power BI.
- **Universe & Webi to DAX Rules (`get_sap_bo_conversion_rules`)**: Retrieve technical conversion rules for `UNIVERSE_CONTEXTS`, `AT_PROMPT_FUNCTION`, `AT_SELECT_REUSE`, `DERIVED_TABLE`, and `WEBI_MERGED_DIMENSIONS`.
- **Architecture Consult Booking (`request_sap_bo_architecture_consult`)**: Register a formal enterprise architecture consultation and feasibility assessment for decommissioning SAP BusinessObjects in favor of Power BI.
