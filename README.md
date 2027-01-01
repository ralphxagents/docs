# RalphX Documentation

**Read-only agents for X Layer with verifiable permission records**

[Website](https://ralphxagents.com/) · [Agent Desk](https://ralphxagents.com/app/) · [Verify a record](https://ralphxagents.com/#verify) · [Project updates](https://x.com/RalphXagents)

## $RALPH launch

| Detail | Schedule |
| --- | --- |
| Project | RalphX |
| Ticker | **$RALPH** |
| Launch time | **15:00 UTC** · 22:00 WIB |
| Launch date | To be announced |
| Launchpad | [Xeno](https://xeno.cash/) · [@XenoDotCash](https://x.com/XenoDotCash) |
| Network | [X Layer](https://x.com/XLayerOfficial) · Chain ID 196 |

The launch time is scheduled for **15:00 UTC**. Check [RalphX announcements](https://x.com/RalphXagents) for the launch date and the official listing link. The Xeno link above opens the launchpad homepage.

## Start here

RalphX helps you inspect X Layer blocks, watch outgoing wallet activity and check the history of permissions you granted to a Block Reader. You can use these tools with public data. No wallet connection or private key is required.

| I want to… | Open | What to look for |
| --- | --- | --- |
| Inspect an individual transaction | [Transaction Map](https://ralphxagents.com/) | Select a dot to pause the feed and see its transaction hash. |
| Compare recent blocks | [Network Pulse](https://ralphxagents.com/#work) | Switch between transaction counts and gas utilization. |
| Run a timed reading session | [Block Reader](https://ralphxagents.com/#work) | Choose a duration, grant access and revoke it early. |
| Monitor a public address | [Wallet Watch](https://ralphxagents.com/app/) | Review outgoing OKB transfers and filter alerts. |
| Check a signed export | [Record Verifier](https://ralphxagents.com/#verify) | Select the exported JSON and inspect the last signed event. |

## Your first Block Reader session

1. Open Block Reader and register an agent. The browser creates a temporary signing key in the current tab.
2. Choose **1 minute** and grant access. While the grant is active, the reader checks for a new block every three seconds.
3. Export the permission history. Keep this first file for comparison.
4. Revoke the grant before the minute ends, then export a second file.
5. Open Record Verifier and check each file separately. Compare the number of events and the last recorded action.

Both files can pass verification. The first captures the grant. The second also captures the revocation. The earlier file remains a valid historical record, so always check which export you are reviewing.

**Export before reloading.** Refreshing or closing the tab clears its temporary signing key and in-memory history.

## Reading network activity

Transaction Map shows a sampled block. Each dot represents one transaction. Select a dot to inspect its hash, then resume the feed when you are ready to move on.

Network Pulse lets you compare several samples. Transaction count measures how many transactions a block contains. Gas utilization measures the share of its gas limit consumed. A block with fewer transactions can consume more gas if those transactions require more computation.

The browser may skip blocks between samples. A paused feed, an inactive tab or an RPC interruption can create gaps. Use the displayed block number when comparing observations.

### AI block analysis

During an eligible session, request a short explanation of a recent block. The gateway checks the signed permission history and request authorization, then retrieves public block data. The model receives block statistics. The returned height identifies the block used for the report.

The network may advance while the report is generated. Compare the report with the same block height. Requests are subject to shared limits, and a failed attempt can still consume quota.

## Wallet Watch

Open [Agent Desk](https://ralphxagents.com/app/) in the browser profile you plan to use later.

1. Enter a public X Layer wallet address.
2. Choose a monitoring period and a threshold in OKB.
3. Start the monitor. The server worker can continue checking the address after you close the tab.
4. Return in the same browser profile. Use **Alerts only** to review transfers that triggered your threshold.
5. Request an AI summary if available. You can also stop the monitor early.

### Coverage and limitations

| Covered | Outside current coverage |
| --- | --- |
| Successful outgoing top-level native OKB transfers with a destination | ERC-20 transfers, internal transfers and contract creation |
| In-app threshold alerts | Push notifications and email delivery |
| Observations during the monitoring period | A complete historical ledger of the wallet |

The worker checks blocks behind the network tip. RPC outages, missed checks and busy wallets can cause gaps. Check the last processed block before interpreting an empty activity history.

The browser stores a private workspace token locally. Anyone with the token can access that workspace. Clearing site data can disconnect you from the monitors. The worker removes expired monitor data on a scheduled check seven days after expiry.

## How verification works

Block Reader uses **SLH-DSA-SHA2-128s** signatures for its permission journal. The journal includes a public key and an ordered sequence of signed events. Each event is linked to the history that came before it.

| Event | Meaning |
| --- | --- |
| `register` | Establishes the agent name for the session. |
| `grant` | Records the authorized task and duration. |
| `revoke` | Records early withdrawal of the grant. |

The verifier checks signatures, event order and the permitted contents of each event. A passing result establishes consistency with the key in the file. To associate the record with a particular session, compare it with a trusted copy of the public key and latest journal head.

The signatures cover permission events. They do not prove that a model ran, establish the current state of an older export or certify the token contract.

### Verify from the command line

With Node.js 24, Git and npm installed, run the following commands.

```sh
git clone https://github.com/ralphxagents/ralphx.git
cd ralphx
npm ci
node check.mjs /path/to/record.json
```

Replace the last argument with your exported file path. After installation the default check runs locally. A successful check prints the public key, journal head, status and expiry. A grant can have expired even if the last signed event is still a grant.

For the optional read-only RPC check, see the [core verification guide](https://github.com/ralphxagents/ralphx#verify-an-exported-journal).

## Architecture

| Component | Where it runs | Responsibility |
| --- | --- | --- |
| Web interface | Browser | Displays public network samples and manages the Block Reader session. |
| Journal verifier | Browser or Node.js | Checks the signed events in an export. |
| Gateway | Server | Checks analysis requests, applies usage limits and requests model summaries. |
| Monitor worker | Server | Checks public addresses and stores observations for Wallet Watch. |

The public network feed operates separately from a timed Block Reader grant. Revoking a grant stops the associated reader. To stop a Wallet Watch monitor, use the controls in Agent Desk.

## Troubleshooting

| Question | What to check |
| --- | --- |
| Why did my Block Reader session disappear? | The signing key lives in the tab. Start a new session and keep any previous exports. |
| Why is an old record still valid? | Its signatures can still be valid. Check the last event and expiry against the latest trusted record. |
| Why is my monitor missing? | Return to the browser profile used to create it and check whether site data was cleared. |
| Why is analysis unavailable? | Check the grant, shared quota and gateway availability. |
| Why does the network chart still update after revocation? | Public network sampling is independent of Block Reader permissions. |

## Development roadmap

The following are research and development directions. The current alpha enforces reader permissions in the application.

- **Onchain permits** — Explore usage limits and revocation through a separate [contract simulation](https://github.com/ralphxagents/contracts).
- **Multi-agent coordination** — Investigate how a wallet monitor could hand an observation to a block reader and a summary agent.
- **Programmable policies** — Explore combining a time limit with a maximum number of requests.

## Developer resources

- [Core](https://github.com/ralphxagents/ralphx) — Journal encoding, verification examples and local workspace setup.
- [App](https://github.com/ralphxagents/app) — Public website, Agent Desk and standalone dashboard.
- [Gateway](https://github.com/ralphxagents/gateway) — API routes, background worker and deployment instructions.
- [Contracts](https://github.com/ralphxagents/contracts) — Experimental permit simulations with a separate signing format.

For documentation corrections, [open an issue](https://github.com/ralphxagents/docs/issues). Include the section title and the behavior you observed. Remove credentials, workspace tokens and private configuration from screenshots.
