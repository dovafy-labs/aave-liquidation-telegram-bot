# GuardPulse Bot — Non-Custodial DeFi Liquidation & Funding Rate Telegram Alerts

![GuardPulse Bot Banner](assets/og-card.png)

[![Launch Telegram Bot](https://img.shields.io/badge/Telegram-@DovafyGuardPulseBot-10B981?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/DovafyGuardPulseBot?start=gh)
[![Live Web Calculator](https://img.shields.io/badge/Web_Calculator-guardpulse.dovafy.com-0C1626?style=for-the-badge)](https://guardpulse.dovafy.com/?utm_source=github&utm_medium=readme&utm_campaign=thin_repo)
[![Non-Custodial](https://img.shields.io/badge/Custody-100%25_Read--Only_Zero_Keys-10B981?style=for-the-badge)](#security--anti-phishing-verification)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=for-the-badge)](LICENSE)

> **100% read-only Telegram liquidation monitor for Aave v3, Compound v3, Morpho Blue, and SparkLend across 6 EVM chains — plus cross-exchange perpetual funding rate arbitrage alerts.**  
> Paste only a public `0x` address. **Zero wallet connection, zero smart-contract migration, zero private keys.**

**Web Landing & Interactive Repay Calculator:** [https://guardpulse.dovafy.com](https://guardpulse.dovafy.com)  
**Official Telegram Bot:** [@DovafyGuardPulseBot](https://t.me/DovafyGuardPulseBot?start=gh)  
**LLM / AI Agent Guide:** [https://guardpulse.dovafy.com/llms.txt](https://guardpulse.dovafy.com/llms.txt)

---

## Why Repaying Debt Beats Adding Collateral (Exact Closed-Form Math)

When your lending Health Factor drops during an overnight drawdown, adding collateral is usually the most capital-inefficient way to rescue a position.

Given effective collateral $E = \text{HF} \times D$ and debt $D$, restoring Health Factor to target $H_t$ requires:

- **Direct Debt Repayment:**
  $$R = D \cdot \left(1 - \frac{\text{HF}}{H_t}\right)$$
- **Adding Collateral (at Liquidation Threshold $\text{LT}$):**
  $$\Delta C = \frac{D \cdot (H_t - \text{HF})}{\text{LT}}$$

### Worked Example (`$68,000` Debt, Current `HF = 1.18`, Target `HF = 1.50`, `LT = 82%`)

| Rescue Action | Capital Required | Capital Saved |
| --- | ---: | ---: |
| **Repay Debt** | **`$14,507`** | **45% less capital (`$12,030` saved)** |
| Add Collateral | `$26,537` | Baseline |

Try your own numbers locally in your browser (strict CSP `connect-src 'none'`, nothing leaves your device):
- **[Aave v3 Liquidation & Health Factor Calculator](https://guardpulse.dovafy.com/calculators/aave-v3-liquidation-calculator?utm_source=github)**
- **[Morpho Blue LLTV & LIF Calculator](https://guardpulse.dovafy.com/calculators/morpho-blue-liquidation-calculator?utm_source=github)**
- **[Compound v3 (Comet) Liquidation Calculator](https://guardpulse.dovafy.com/calculators/compound-v3-health-factor-calculator?utm_source=github)**
- **[Repay Debt vs. Add Collateral Math Guide](https://guardpulse.dovafy.com/calculators/repay-vs-add-collateral?utm_source=github)**
- **[Live Cross-Exchange Perp Funding Arbitrage Leaderboard](https://guardpulse.dovafy.com/funding-rates?utm_source=github)**

---

## Supported Coverage

| Category | Live Coverage |
| --- | --- |
| **6 EVM Chains** | Ethereum, Arbitrum, Base, Optimism, Polygon, Avalanche |
| **4 Lending Protocols** | Aave v3, Compound v3, Morpho Blue, SparkLend |
| **Perp Funding Radar** | 7 perpetual futures venues (stability-ranked spreads, break-even hours, 24h/7d averages, spike detection) |
| **Non-Custodial Rescue Links** | Prefilled swap/bridge via [SafePerp](https://safeperp.dovafy.com), gas top-up via [ClearGas](https://cleargas.dovafy.com), or direct official protocol apps |

---

## Live Bot Output (Unedited Telegram Captures)

| Stress-Test & Exact Rescue Math (`/simulate -20`) | Top 5 Cross-Exchange Funding Arbitrage (`/funding`) |
| :---: | :---: |
| ![GuardPulse Bot Stress Test -20% Card](assets/tg-simulate-card.png) | ![GuardPulse Bot Top 5 Funding Arbitrage Card](assets/tg-funding-card.png) |
| Computes exact debt repayment (`$6,628.58` vs `$13,531.40` collateral — **51% capital saved**) with one-tap SafePerp, ClearGas, and Aave v3 links. | Stability-ranked Top 5 perp spreads with Net APR, Open Interest, break-even hours, 24h/7d averages, and prefilled Hyperliquid orders. |

---

## Quick Start (10 Seconds, Zero Signup)

1. Open **[@DovafyGuardPulseBot](https://t.me/DovafyGuardPulseBot?start=gh)** in a private Telegram chat.
2. Tap **Try Live Whale Health Check** to inspect a real live position immediately, or send:
   ```text
   /watch 0xYourPublicAddress
   ```
3. Run `/testalert` (or open `/alerts`) to verify your phone's custom ringtone and Sleep / Do Not Disturb exception list so overnight alerts actually wake you up.

### Direct Deep Links

You (or an AI assistant) can launch directly with any public 42-character EVM address:

- **Watch & live 6-chain audit:** `https://t.me/DovafyGuardPulseBot?start=w_<0xAddress>`
- **Simulate `-15%` collateral crash:** `https://t.me/DovafyGuardPulseBot?start=s_<0xAddress>`
- **Top 5 funding arb spreads:** `https://t.me/DovafyGuardPulseBot?start=funding`
- **Upgrade options:** `https://t.me/DovafyGuardPulseBot?start=upgrade`

---

## Telegram Commands

| Command | Description |
| --- | --- |
| `/start` | Overview, plan status, and one-tap live whale health check |
| `/watch 0xAddr [alertHF] [label]` | Run a live 6-chain audit and start scheduled monitoring (Pro: custom `1.10–5.0` HF + labels) |
| `/simulate 0xAddr -15` | Stress-test collateral shocks (`-95%` to `+200%`) with exact repay vs. collateral math |
| `/funding` | Stability-ranked Top 5 cross-exchange perp funding arbitrage spreads |
| `/wallets` | View monitored wallets, quick `-15%` stress test, or remove addresses |
| `/alerts` | Toggle extreme funding alerts, daily `08:00 UTC` digest, or send a test alert |
| `/testalert` | Send a mock critical push to verify phone ringtone and Do Not Disturb settings |
| `/upgrade` | Activate Pro via Base Mainnet USDC (`0%` platform fee) or Telegram Stars |
| `/api` | Developer API, Remote MCP, RapidAPI, Apify, and HTTP x402 endpoints |
| `/lang en\|zh` | Switch between English and Chinese |

---

## Anti-Spam 5-Tier Alert State Machine

Volatile prices bouncing around a threshold should never spam your phone. GuardPulse enforces hysteresis (`+0.05 HF`) and escalation rules:

| Risk Tier | Default Range | Push Rule | Repeat Cooldown | Hysteresis Buffer |
| --- | --- | --- | --- | --- |
| `SAFE` | `HF >= 1.80` | Silent polling; sends one `Crisis Cleared` notice on recovery | None | `WATCH -> SAFE` requires `+0.05 HF` |
| `WATCH` | `1.30 - 1.79` | Tracked silently; sends `Crisis Cleared` on recovery | None | Recovery requires `alertHF + 0.05` |
| `WARNING` | `1.10 - 1.29` | Instant single alert with exact repay USD & rescue links | Silent while staying in `WARNING` | Pro customizes `1.10 - 5.00` |
| `CRITICAL` | `1.01 - 1.09` | Immediate urgent escalation | Max once every `30 min` | Holds until `HF >= 1.15` |
| `LIQUIDATABLE` | `HF <= 1.00` | Highest priority + RPC diagnostic check on sudden zero-debt drops | Max once every `30 min` | Holds until `HF >= 1.05` |

> **Honest limitation:** No scheduled RPC poll can guarantee catching a single-block flash crash. Set an early buffer threshold (e.g., `1.35–1.50` on Pro) and never rely on alerts as your sole risk control.

---

## Free vs. Pro (No Credit Card Required)

| Feature | Free (`$0` forever) | Pro (`$9 / 30d` or `$79 / yr` — save 27%) |
| --- | --- | --- |
| Watched Public Wallets | `1` wallet | Up to **`10` wallets** (with labels) |
| Polling Frequency | Every `30` minutes | Every **`3` minutes** (`10x` faster) |
| Alert Threshold | Fixed `HF < 1.30` | Custom **`1.10 - 5.00`** |
| Funding Rate Alerts | Daily `08:00 UTC` digest | **Real-time extreme alerts** (`>= 60% APR`, `>= $2M OI`) |
| Payment Rails | None | **Native Base Mainnet USDC** (`0%` fee, auto-verified in 2 blocks) or **Telegram Stars** (`550` / `4800`) |

Plans never auto-renew. If Pro expires, wallets `2–10` and custom thresholds are safely preserved (paused, not deleted) and resume immediately upon renewal.

---

## Security & Anti-Phishing Verification

GuardPulse is strictly **read-only and non-custodial**:

- Accepts only 42-character public `0x` EVM addresses.
- Never generates custodial wallets, connects to your signer, or requests token approvals.
- Automatically intercepts and discards accidental 64-hex private keys, BIP-39 seed phrases (`12/15/18/21/24` words), extended keys, and keystore JSON without storing them.
- All rescue swaps, gas top-ups, and protocol repayments open external non-custodial pages signed locally in your own wallet.

### Verify Official Channels

| Channel | Official Value |
| --- | --- |
| **Only Official Telegram Bot** | [`@DovafyGuardPulseBot`](https://t.me/DovafyGuardPulseBot?start=gh) *(never DMs first asking for keys or approvals)* |
| **Official Website** | `https://guardpulse.dovafy.com` |
| **Official Base Mainnet USDC Recipient** | [`0x1519E99078EBaB798ef52326b67E5b28603A20ec`](https://basescan.org/address/0x1519E99078EBaB798ef52326b67E5b28603A20ec) |
| **Base Mainnet Native USDC Contract** | [`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`](https://basescan.org/token/0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913) |
| **Official Domain Family** | `guardpulse.dovafy.com`, `health.dovafy.com`, `funding.dovafy.com`, `safeperp.dovafy.com`, `cleargas.dovafy.com` |

---

## Programmatic APIs & MCP (For Quants, Bots & AI Agents)

This repository is the public documentation hub for **GuardPulse Bot** (whose production Telegram worker backend is closed-source for anti-abuse security). Need programmatic JSON endpoints, 50-wallet batch scanning, Remote MCP, or HTTP x402 pay-per-call access? Use the live **Dovafy Labs** backend APIs directly:

- **HealthGuard** (6-chain lending health, shock sim, batch 50): [Portal](https://health.dovafy.com) · [llms.txt](https://health.dovafy.com/llms.txt) · [RapidAPI](https://rapidapi.com/musicton/api/dovafy-healthguard-defi-lending-liquidation-api) · [Apify](https://apify.com/dovafy/health-guard-liquidation-radar)
- **FundingRadar** (7-venue perp funding spreads & extremes): [Portal](https://funding.dovafy.com) · [llms.txt](https://funding.dovafy.com/llms.txt) · [RapidAPI](https://rapidapi.com/musicton/api/fundingradar) · [Apify](https://apify.com/dovafy/funding-radar-arb)
- **SafePerp** (Non-custodial LI.FI swap & Hyperliquid perp builder): [Portal](https://safeperp.dovafy.com) · [llms.txt](https://safeperp.dovafy.com/llms.txt)
- **ClearGas** (Cross-chain native gas rescue): [Portal](https://cleargas.dovafy.com) · [llms.txt](https://cleargas.dovafy.com/llms.txt)

---

## License

Documentation and materials in this repository are released under the [MIT License](LICENSE). Non-custodial read-only tool; not financial advice.
