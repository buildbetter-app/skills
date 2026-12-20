# BuildBetter marketplace tracker

Repository and PR status verified: 2026-12-20. The latest direct Anthropic and
OpenAI portal readback in the available publisher session was 2026-12-04. This
tracker records the public evidence and remaining action for each distribution
surface. A scan, a GitHub merge, or a prepared form does not count as
marketplace approval.

## Submitted, in review, or live

| Marketplace / surface | Stage | Evidence | What is ready | Next action or blocker |
| --- | --- | --- | --- | --- |
| Claude connector directory | In review | [Existing submission](https://claude.ai/directory/manage/buildbetter) | Production MCP, OAuth discovery, listing copy, permissions summary and tool snapshot refresh attempt | Anthropic must refresh the reviewer snapshot or provide the failed connector-read error. The portal still showed the August 4 snapshot after the refresh attempt. |
| Claude Code plugin marketplace | In review; not live | [Claude submissions](https://claude.ai/directory/manage) (open BuildBetter.ai → Versions) · [latest source commit](https://github.com/buildbetter-app/skills/commit/8c8a29f4935fc182bbc9707077f72f07069ef68a) | v0.6.3 fetched 23 files, passed validation and security, meets directory policy with the credential warning waived | Anthropic reviewer action. The portal says “No reviewer action recorded” and “Not published: it waits for an Anthropic reviewer.” The old v0.6.2 refusal is not a current finding. |
| ChatGPT / OpenAI plugin marketplace | Public listing; scan status needs a fresh portal readback | [Publisher portal](https://platform.openai.com/plugins/manage/plugin_asdk_app_699e3e4e050881919b373090d3059dc5?tab=mcp&mcp=server%3Abuildbetter) | Public MCP entry, OAuth discovery, reduced catalog and prior scan remediation | Recheck the current scan and tool publication state in the OpenAI portal. No duplicate submission is needed from this repository. |
| Official MCP Registry | Live | [Registry entry](https://registry.modelcontextprotocol.io/?q=io.github.buildbetter-app%2Fbuildbetter) · [server.json](../../server.json) | Remote-only entry `io.github.buildbetter-app/buildbetter`, registry version `0.1.0` | Monitor registry readback when the server metadata changes. |
| Glama | Listed | [BuildBetter on Glama](https://glama.ai/mcp/servers/buildbetter-app/BuildBetter-MCP) | Public server listing | Keep listing metadata current when the production contract changes. |
| MCP.directory | Submitted / review status not rechecked | [MCP.directory](https://mcp.directory/) | Submission packet and production endpoint | Check the existing submission receipt and review state; do not create a duplicate. |
| PulseMCP | Blocked by intake | [PulseMCP](https://pulsemcp.com/) | Listing copy and endpoint are ready | New submissions were paused at the last verification. Retry only when intake reopens. |

## Ready to submit after the stated gate

| Marketplace / surface | Stage | Evidence | What is ready | Exact gate before submission |
| --- | --- | --- | --- | --- |
| Gemini CLI extension gallery | Prepared in PR; topic submitted; not listed until merge | [Gemini extension release guide](https://geminicli.com/docs/extensions/releasing/) · this repository's [`gemini-extension.json`](../../gemini-extension.json) · [repository topic](https://github.com/buildbetter-app/skills) | Root manifest points at `https://mcp.buildbetter.app`; existing `skills/` is bundled automatically by Gemini CLI; the `gemini-cli-extension` topic is now set | Merge this PR so the manifest reaches the default branch, then wait for the daily crawler. Verify with `gemini extensions install https://github.com/buildbetter-app/skills` and the gallery after indexing. |
| Cursor Marketplace | Prepared; no submission receipt | [Cursor publish page](https://cursor.com/marketplace/publish) · [plugin package](../../plugins/buildbetter-grok/) | Public repository, `.cursor-plugin/marketplace.json`, plugin path and production MCP | Cursor publisher sign-in plus native install, OAuth and tool-call QA. Submit the public repository after that QA and record the receipt. |
| Grok connectors / plugin catalog | Custom connector prepared; public catalog unverified | [Grok connectors](https://grok.com/connectors) · [plugin package](../../plugins/buildbetter-grok/) | Production URL, OAuth setup and portable plugin | Run native Grok OAuth/tool-call QA and confirm the official public-catalog admission route. A custom connection is not a catalog submission. |
| Google Connected Apps / Gemini app surface | Prepared; no receipt | [Connected Console](https://connected.google.com) · [Google listing copy](../../distribution/google/listing.json) | Listing copy, legal URLs, OAuth discovery and 512px asset | Connected Console access, owner-accepted agreement, immutable category/availability choices, domain challenge, redirect registration, seeded reviewer account and authenticated Gemini QA. |

## Blocked by seller registration, commercial terms, or partner access

| Marketplace / surface | Stage | Prepared materials | Exact blocker / Spencer decision |
| --- | --- | --- | --- |
| AWS Marketplace — AI Agents & Tools | Preparation only | [AWS application fields](../../distribution/submissions.json), production MCP instructions and error handling | Seller account access, commercial model/pricing, buyer registration and fulfillment, subscription/cancellation handling, and seller validation are missing. **Decision needed:** choose the AWS commercial model and confirm the authorized seller account/fulfillment owner. |
| Microsoft 365 Copilot / Partner Center | Preparation only | [Declarative agent template](../../distribution/microsoft365/declarativeAgent.json), [dynamic MCP template](../../distribution/microsoft365/ai-plugin.template.json) and ZIP builder | Publisher enrollment, app UUID, OAuth vault reference, verified callback/scopes, 32px white outline icon, tenant sideload QA and Partner Center review access are missing. **Decision needed:** provide the Microsoft publisher/app registration owner and supported offer type. |
| Salesforce AgentExchange | Preparation only | Shared listing copy and remote MCP QA plan | Partner enrollment, supported solution registration, Agentforce external-MCP auth, security review and reviewer access are missing. **Decision needed:** identify the Salesforce partner account/owner for enrollment. |
| Meta AI Connectors / Muse | Submitted; approval unverified | [Meta connector form](https://dev.meta.ai/products/connectors) (the existing session captured a confirmation page) | Product pitch, company details and MCP/OAuth description were submitted | Meta must confirm admission and the product-specific connector contract. **Decision needed:** none for the existing submission; identify the applicant only if Meta requests a follow-up. |
| GCP marketplace | Research only | Shared OAuth and MCP listing copy | No verified GCP marketplace submission route or publisher account was found in the existing materials. **Decision needed:** identify the Google Cloud publisher account and paid/free offer path before any application. |
| Slack Marketplace | Owned by other sessions | Existing Slack work is outside this tracker | Per the project charter, this tracker does not modify or resubmit Slack. |

## Submission safety

The public packages use user-delegated OAuth. They do not contain passwords,
tokens, reviewer credentials, customer data, or service-account keys. Paid
listings, seller enrollment, tax/banking forms, legal agreements, and new IAM or
OAuth grants remain explicit gates rather than inferred approvals.
