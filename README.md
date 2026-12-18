# Xiaochu Compliance Partnerships

Developer partnerships for teams building EU product-listing and safety-evidence workflows. Try a public example before deciding whether an integration fits your catalog, PIM, or marketplace workflow.

## Try it without sharing a catalog

**Local listing checklist.** With Node.js 22+ and npm, run the fictional-product demo:

```sh
npx -y gpsr-mcp@0.3.3 --demo
```

The [GPSR MCP project](https://github.com/outsmall/gpsr-mcp) documents how to connect a local stdio host and call `review_listing_fields` with synthetic rows. No store login or API key is needed for the local tool.

**Read-only evidence search.** Add `https://agent.xiaochucompliance.com/agent-tools/mcp` to a Streamable HTTP MCP client. Try `search_legal_sources` with `GPSR technical documentation` or `search_risk_cases` with `toy lighter burn hazard`. These tools return references from covered snapshots for human review; they do not establish current legal requirements or certify products.

## Explore an integration

If you're building an ERP, PIM, marketplace, or developer tool, tell us which workflow you want to test and which MCP host you use. Please use fictional products or public queries and do not send customer records, product files, or credentials.

[Xiaochu Compliance](https://xiaochucompliance.com/) · [Developer partnerships](mailto:partners@xiaochucompliance.com)