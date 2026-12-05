# TradeGuard: Safe AI Trading

**Core Principle:** *"AI Proposes, Code Decides."*

TradeGuard is a safety, verification, and risk-control layer positioned between AI models and market execution. Rather than letting an AI model directly control trades or bypass risk rules, TradeGuard treats AI outputs as proposals that must pass adversarial critique, isolated backtesting, and a deterministic, non-AI Risk Gate before any order is executed.

---

## Problem Statement

Large Language Models (LLMs) and AI trading tools can analyze news and draft strategies, but relying on them directly introduces three major risks:

* **Hallucinations and flawed logic:** AI can generate confident or syntactically valid logic that contains fatal financial errors, such as inverted stop-loss rules or unbounded position sizes.
* **Lack of pre-execution validation:** Moving straight to live trading without rigorous historical testing exposes accounts to unexpected drawdowns.
* **Uncontrolled execution risk:** Giving AI direct execution authority without hard, non-bypassable limits can wipe out an account during bad signals, volatility spikes, or flash crashes.

---

## Four-Stage Pipeline

Every strategy and trade moves through a structured verification flow, with every decision recorded in an explainable **AI Thought Log** (audit trail):

1. **Strategy Generation & Adversarial Review:** A Strategy Agent (using Gemini, news sentiment via FinBERT and LLM, and price action) proposes a medium-term strategy (15 to 20 days), while an Adversary Agent critiques weaknesses such as false signals or sideways-market whipsaws.
2. **Isolated Sandbox Backtesting:** The proposed strategy runs in a locked-down environment (Docker container with restricted access) on historical data, factoring in transaction fees and slippage, and is accepted or rejected based on risk-adjusted return and drawdown.
3. **Trading Bot & Regime Monitoring:** Approved strategies guide a real-time bot that monitors market conditions and proposes trades, while a regime classifier (such as Random Forest regime detection) watches for market shifts that require updating the strategy and re-running sandbox validation.
4. **Deterministic Risk Gate:** Plain, non-AI code independently checks every proposed trade against hard-coded limits before execution, and automatically rejects trades if inputs are missing or checks fail.

---

## Hard-Coded Risk Gate Limits

The Risk Gate is deterministic code that the AI cannot modify or bypass:

| Rule | Limit | Behavior |
| :--- | :--- | :--- |
| **Maximum Trade Size** | 5% of account | Rejects oversized positions |
| **Maximum Daily Loss** | 3% of account | Pauses all trading for the rest of the day |
| **Stop-Loss** | 15% per trade | Caps downside on individual positions |
| **Take-Profit** | 30% per trade | Locks in target gains |
| **Worst-Case Single-Trade Loss** | 0.75% of account | 5% max position size × 15% stop-loss |

---

## Execution Modes & Auditability

* **Copilot Mode:** Displays each proposed trade with its reasoning so the user can manually approve or reject it.
* **Autopilot Mode:** Allows automated execution strictly inside the Risk Gate after sandbox validation and a mandatory two-week demo-account validation period.
* **AI Thought Log:** Logs every proposal—whether executed or rejected—along with strategy details, adversary objections, reasoning, Risk Gate outcomes, and the exact rule triggered.

---

## Scope & Evaluation

* **Market & Broker Scope:** Designed to be broker-agnostic and scalable for global markets via a modular adapter layer, while scoping the prototype demonstration to **US equities** with daily data and demo/paper accounts (with optional user-attached broker accounts and future expansion to other markets or asset classes).
* **Evaluation Focus:** Measures how well the sandbox rejects flawed strategies, how effectively the Risk Gate limits drawdown, and how verified strategies compare against simple baselines such as **Buy-and-Hold** and **Moving Average crossover** using risk-adjusted metrics (such as Sharpe ratio and maximum drawdown) with fees and slippage included.
