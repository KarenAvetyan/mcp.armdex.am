<img src="https://armdex.am/icons/armdex-mcp-512.png" alt="Armdex logo" width="96">

# Armdex MCP server

Armenian market data for AI apps: shares, bonds, exchange rates, Central Bank statistics, bank financials, and calculators for bonds, salaries and loans.

- **Address:** `https://mcp.armdex.am/mcp` (Streamable HTTP)
- **Free**, with no account or key
- **Read-only:** it does not trade, and has no access to your accounts
- **End-of-day data**, with the date of the data in the answers

This repository is the server's documentation and the place to report problems. The server is hosted by [Armdex](https://armdex.am/en/), and its source code is not published here.

## Connect

**Claude (web, desktop, mobile):** open [Armdex in the Claude directory](https://claude.ai/directory/armdex) and connect it.

**Claude Code:**

```sh
claude mcp add --transport http armdex https://mcp.armdex.am/mcp
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "armdex": { "url": "https://mcp.armdex.am/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "armdex": { "type": "http", "url": "https://mcp.armdex.am/mcp" }
  }
}
```

**Other apps:** add a remote MCP server with the address above and no authentication. More on [armdex.am](https://armdex.am/en/for-ai-agents/#connect).

## What you can ask

- When are the next coupon payments on Ameriabank's bonds?
- Which dram bonds mature in 2027, and what do they yield after tax?
- Does ACBA Bank's bond ACBABI pay more than a bank deposit of the same term, after tax?
- How has the dram's official rate to the dollar changed this year?
- What is the average mortgage rate in drams now, and what was it five years ago?
- Rank Armenia's banks by assets, loans and net profit at the last quarter end.
- Which companies paid the most tax in Armenia this year, and which of them are listed on the exchange?
- What does an employee with a gross salary of AMD 400,000 take home?
- What is the average salary in IT, and how much did it grow in a year?
- What did bread and petrol cost in 2010, and what do they cost now?

## Tools

### Securities on the exchange (AMX)

| Tool | Gives |
|---|---|
| `search_securities` | Securities by ISIN, ticker, name or issuer, with filters |
| `get_security` | One security's terms, coupon dates, issuer and major shareholders; for bonds also what their final terms and prospectuses say, AMX's values they contradict, and warnings |
| `compare_securities` | Terms and prices of many securities in one call |
| `get_latest_eod_quote` | The newest end-of-day price and yield |
| `get_quote_history` | Daily history of one security, about the last 12 months; for shares also month-end prices since 2020 |
| `get_negotiated_deals` | Negotiated (off-book) deals one by one |
| `get_market_day` | Every security of one market on one day |
| `get_market_monthly` | Trades and value traded per market and month since May 2019 |
| `get_bond_payments` | Coupon and maturity dates of all bonds |
| `get_dividends` | Dividends per share and the years without one, read from issuers' documents (not complete) |
| `get_issuer_disclosures` | Issuers' news and documents, with links |
| `get_investor_calendar` | The exchange's calendar of issuers' events |
| `get_government_auctions` | Government bond auctions and their results |
| `get_corporate_auctions` | Placements of corporate bonds and shares |
| `get_repo_deals` | Repo and basket repo deals |
| `get_exchange_members` | The banks and brokers that trade on the exchange |
| `get_trading_holidays` | Days without trading |

### Central Bank, public finance and the economy

| Tool | Gives |
|---|---|
| `get_exchange_rates` | Official exchange rates since 2000, and gold and silver prices |
| `get_policy_rates` | The refinancing, Lombard and deposit rates since 2004 |
| `get_yield_curve` | The government bond yield curve on one day |
| `get_yield_curve_history` | One term of the curve day by day since 2013 |
| `get_bond_index` | The Central Bank's government bond indexes |
| `get_cba_bond_prices` | The Central Bank's prices of securities it accepts in repo |
| `get_cba_operations` | The Central Bank's operations with banks |
| `get_bond_turnover` | Secondary market trades in government bonds |
| `get_repo_turnover` | The whole repo market |
| `get_interbank_turnover` | Loans between banks |
| `get_cba_statistics` | Inflation, GDP, home prices, bank rates, public debt, the state budget and more |
| `get_armstat_statistics` | Average wages by month, industry and region, unemployment, monthly economic activity, industrial output, and retail prices of 77 goods and services (Armstat) |

### Banks, companies and funds

| Tool | Gives |
|---|---|
| `get_bank_financials` | Banks' main figures from their own reports (not complete) |
| `get_company_financials` | Main figures of the other companies with bonds, from their own reports (not complete) |
| `get_banking_system` | Totals and ratios of all banks together |
| `get_credit_ratings` | Fitch's, Moody's and S&P's ratings of Armenia and its banks, as announced by the Ministry of Finance and the banks (not complete) |
| `get_top_taxpayers` | The 1,000 largest taxpayers each quarter since 2018 |
| `get_pension_funds` | Prices and returns of the six mandatory pension funds since 2014 |

### Calculators

| Tool | Gives |
|---|---|
| `calculate_bond` | A bond's yield, price, accrued interest and payments, before and after tax |
| `compare_bonds_with_deposits` | Bonds against bank deposits of the same term, after tax |
| `calculate_share_return` | A share's total return with dividends, for purchases since 2020 |
| `calculate_net_salary` | Net salary from gross, or gross from net |
| `calculate_loan` | Loan and mortgage payments, effective rate and early repayment |

### Coverage

| Tool | Gives |
|---|---|
| `get_data_coverage` | How far back and how recent each source is |

The server also offers five skills, for apps that support them: `armenian-market-data`, `armenian-bonds-and-deposits`, `armenian-shares`, `armenian-net-salary` and `armenian-loans-and-mortgages`.

## Data sources

| Source | Data |
|---|---|
| [Armenia Stock Exchange (AMX)](https://amx.am/en) | Prices, security terms, issuers, auctions, repo deals |
| [Central Bank of Armenia](https://www.cba.am/) | Exchange rates, policy rates, yield curves, statistics |
| [Ministry of Finance](https://minfin.am/) | Public debt, state budget |
| [Statistical Committee (Armstat)](https://armstat.am/en/) | Wages, employment, economic activity, industry, retail prices |
| [State Revenue Committee](https://src.am/) | Largest taxpayers |
| [Central Depository of Armenia](https://cda.am/) | Pension fund prices |
| Banks' own reports and announcements | Bank financials, credit ratings |

If you publish figures from an answer, name the original source and the date of the data. A link to [armdex.am](https://armdex.am/en/) is welcome. What each source covers: [data and coverage](https://armdex.am/en/data-and-coverage/).

## Report a problem

Found a wrong figure or a tool that fails? [Open an issue](https://github.com/KarenAvetyan/mcp.armdex.am/issues) with the question you asked, the security or date, and what you expected. Please leave out personal details, as issues are public. You can also write to hello@armdex.am.

## Good to know

- Armdex does not give investment or tax advice. The calculators' tax rules are for individuals resident in Armenia.
- Armdex is not affiliated with AMX, the Central Bank, the Ministry of Finance, the Statistical Committee, the State Revenue Committee or the Central Depository.
- The server logs tool calls and their arguments, not your conversation: [privacy policy](https://armdex.am/en/privacy/). Use of the service: [terms](https://armdex.am/en/terms/).
