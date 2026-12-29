# PulseConvert for Mainframe to AWS Migration

**PulseConvert for Mainframe to AWS Migration** (by Office Solution AI Labs) is an enterprise mainframe modernization plugin for Claude. It connects to the `mainframe-to-aws` MCP server to help modernization architects and engineering teams assess IBM z/OS mainframe estates, choose between refactoring and replatforming, estimate effort, and map mainframe components to AWS.

## Key Capabilities

- **Scope Analysis (`inspect_mainframe_aws_scope`)**: Evaluate automated migration coverage for portfolio analysis, code modernization, JCL batch, CICS online transactions, data migration (Db2 for z/OS, VSAM, IMS), and security and operations.
- **Complexity & Sprint Estimation (`estimate_mainframe_aws_migration`)**: Calculate complexity scores, the recommended strategy (refactor, replatform, or replatform then refactor), sprint durations, and automation hours saved.
- **IBM z/OS mainframe to AWS Mapping (`translate_mainframe_component_to_aws`)**: Retrieve concrete mappings for:
  - Portfolio analysis with AWS Transform for mainframe
  - COBOL to Java refactoring
  - Copybooks and EBCDIC data
  - JCL batch to AWS Step Functions / AWS Batch
  - CICS transactions to REST APIs
  - Db2 for z/OS and VSAM to Amazon Aurora PostgreSQL
  - Replatforming on Rocket Enterprise Server
  - RACF to IAM and application roles
- **Discovery Audit Scheduling (`schedule_mainframe_aws_audit`)**: Book an enterprise discovery audit and feasibility review.

## Installation

```
/plugin install pulseconvert-mainframe-to-aws --marketplace InnovationalOfficeSolution/Claude_plugins
```

## Trademark Notice

This plugin is developed by Office Solution AI Labs. It is not affiliated with or endorsed by Amazon Web Services, IBM, or Rocket Software. AWS is a trademark of Amazon.com, Inc. or its affiliates; IBM, z/OS, CICS, and Db2 are trademarks of IBM.
