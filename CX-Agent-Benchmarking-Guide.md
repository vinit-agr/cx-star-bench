# CX Agent Benchmarking — Complete Guide

*Compiled: 2026-02-19*
*Context: Building evaluation benchmarks for CX (Customer Experience) AI Agents across industries*

---

## Table of Contents

1. [Overview: Why Benchmark CX Agents?](#overview-why-benchmark-cx-agents)
2. [Existing Benchmarks Landscape](#existing-benchmarks-landscape)
3. [τ-bench / τ²-bench Deep Dive (The Gold Standard)](#τ-bench--τ²-bench-deep-dive)
4. [How Benchmarks Prevent Gaming/Overfitting](#how-benchmarks-prevent-gamingoverfitting)
5. [τ²-bench Codebase Structure](#τ²-bench-codebase-structure)
6. [Building CX-* Industry Domains](#building-cx--industry-domains)
7. [CX-finance Domain Specification](#cx-finance-domain-specification)
8. [Implementation Roadmap](#implementation-roadmap)
9. [Resources & References](#resources--references)

---

## Overview: Why Benchmark CX Agents?

### The Problem
CX AI Agents handle customer support across industries (finance, healthcare, telecom, insurance, etc.). But how do you measure if they're actually good?

Traditional metrics like CSAT or resolution rate are **trailing indicators** — they tell you what happened, not why or how to improve.

### What We Need
A benchmark that tests:
- **Multi-turn conversation ability** — Can the agent gather info over multiple exchanges?
- **Tool/API usage** — Can it call the right functions with correct arguments?
- **Policy compliance** — Does it follow business rules consistently?
- **Reliability** — Does it succeed consistently, not just once?

### The Vision
Build **CX-*** benchmarks for different industries:
- `CX-finance` — Banking, payments, disputes
- `CX-health` — Appointments, prescriptions, insurance
- `CX-gov` — Citizen services, permits, taxes
- `CX-insurance` — Claims, policies, coverage
- `CX-edu` — Enrollment, grades, support

---

## Existing Benchmarks Landscape

### Comparison Table

| Benchmark | Creator | Focus | Industries | Status |
|-----------|---------|-------|------------|--------|
| **τ-bench / τ²-bench** | Sierra AI | Multi-turn CX with tools | Retail, Airline, Telecom | ✅ Gold Standard |
| **CXMArena** | Sprinklr | Operational CXM tasks | Generic | New (May 2025) |
| **MultiWOZ** | Cambridge | Task-oriented dialogue | Hotels, restaurants | Academic classic |
| **Microsoft CC Eval** | Microsoft | 3-pillar framework | Generic | Framework only |

### τ-bench / τ²-bench — Why It's the Gold Standard

**Created by:** Sierra AI (Bret Taylor's company — former Salesforce co-CEO)

**Timeline:**
- June 2024 — τ-bench v1 released
- June 2025 — τ²-bench released with telecom domain, RL support, live leaderboard

**Industry Adoption:**
- **Anthropic** — Uses τ-bench in Claude model cards, reports Claude 3.5/3.7 results
- **OpenAI** — GPT-4o, o1, GPT-5 results published
- **Scaled Cognition** — Used for agent foundation model evals
- Featured in official model announcements from major AI labs

**Current Leaderboard (Feb 2025):**
| Model | Retail pass^1 | Airline pass^1 |
|-------|---------------|----------------|
| Claude 3.7 Sonnet | **81.2%** | **58.4%** |
| OpenAI o1 | 73.5% | 54.2% |
| GPT-4o | 60.4% | 42.0% |

### CXMArena — Complementary Benchmark

**Created by:** Sprinklr
**Paper:** https://arxiv.org/abs/2505.09436
**Dataset:** https://huggingface.co/datasets/sprinklr-huggingface/CXM_Arena

**5 Task Types:**
1. **KB Refinement** — Find similar/contradictory knowledge articles
2. **Intent Prediction** — Classify conversation intent
3. **Agent Quality Adherence** — Did agent follow guidelines?
4. **Article Search** — RAG retrieval accuracy
5. **Multi-turn RAG + Tools** — Full agent assistance

**Key Finding:** Even SOTA models achieve only 68% on article search, F1=0.3 on KB refinement.

**Difference from τ-bench:**
- τ-bench = "Can your agent have good conversations?"
- CXMArena = "Can your system do operational tasks?" (KB maintenance, QA, retrieval)

---

## τ-bench / τ²-bench Deep Dive

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      ORCHESTRATOR                           │
│  (coordinates simulation, tracks state, evaluates)          │
└─────────┬────────────────┬────────────────┬─────────────────┘
          │                │                │
          ▼                ▼                ▼
    ┌──────────┐    ┌──────────┐    ┌──────────────┐
    │  AGENT   │◄──►│   USER   │    │ ENVIRONMENT  │
    │(your LLM)│    │(GPT-4o   │    │ (Database +  │
    │          │    │simulator)│    │  Tool APIs)  │
    └──────────┘    └──────────┘    └──────────────┘
```

### The 3 Domains

| Domain | Industry | Focus | Example Tasks |
|--------|----------|-------|---------------|
| **τ-retail** | E-commerce | Orders, returns, exchanges | "Exchange my keyboard for one with clicky switches" |
| **τ-airline** | Travel | Reservations, changes | "Change my basic economy flight to tomorrow" |
| **τ-telecom** | Telecom | Technical troubleshooting | "My internet keeps dropping, help me fix it" |

### What's in Each Domain

```
domain/
├── db.json           # Database — customers, orders, products, etc.
├── policy.md         # Rules the agent MUST follow
├── tasks.json        # Test scenarios with expected outcomes
├── split_tasks.json  # Train/test splits
└── (in src/)
    ├── tools.py      # API functions agent can call
    ├── data_model.py # Pydantic models for database
    └── environment.py # Domain registration
```

### Key Metrics

**pass^1** — Success rate on first attempt
**pass^k** — Reliability: succeeds k times on the SAME task consistently

Example: GPT-4o achieves ~60% pass^1 but drops to ~25% pass^8
→ Even if it succeeds once, it fails on retries (unreliable)

### Evaluation Method

**NOT text comparison** — State-based evaluation:
1. Agent interacts with user + environment
2. Agent makes tool calls, modifies database
3. Compare **final database state** to **expected goal state**
4. Did the booking actually change? Did the refund process?

This is much harder to game than comparing text outputs.

### Task Structure (Example)

```json
{
  "id": "0",
  "user_scenario": {
    "instructions": {
      "task_instructions": "You are detail-oriented and want everything addressed in one go.",
      "domain": "retail",
      "reason_for_call": "You received order #W2378156 and wish to exchange the mechanical keyboard for one with clicky switches and the smart thermostat for one compatible with Google Home.",
      "known_info": "You are Yusuf Rossi in zip code 19122.",
      "unknown_info": "You do not remember your email address."
    }
  },
  "evaluation_criteria": {
    "actions": [
      {"name": "find_user_id_by_name_zip", "arguments": {"first_name": "Yusuf", "last_name": "Rossi", "zip": "19122"}},
      {"name": "get_order_details", "arguments": {"order_id": "#W2378156"}},
      {"name": "get_product_details", "arguments": {"product_id": "1656367028"}},
      {"name": "exchange_delivered_order_items", "arguments": {"order_id": "#W2378156", "item_ids": ["1151293680"], "new_item_ids": ["7706410293"], "payment_method_id": "credit_card_9513926"}}
    ]
  }
}
```

**Key insight:** The user scenario tells the USER SIMULATOR how to behave. The agent doesn't see this — it must discover the info through conversation.

### Policy Example (Retail)

```markdown
# Retail Agent Policy

## Authentication
- Must authenticate user FIRST via email OR name + zip code
- Must verify even if user provides user_id

## Actions Requiring Confirmation
Before any database update (cancel, modify, return, exchange):
- List action details
- Get explicit "yes" confirmation

## Order Rules
- Cancel: only pending orders, reason must be "no longer needed" or "ordered by mistake"
- Modify: only pending orders, same product type only
- Exchange: only delivered orders, same product type only

## Refund Timing
- Gift card: immediate
- Credit card: 5-7 business days

## Escalation
- Transfer to human only if request cannot be handled
- Use transfer_to_human_agents tool, then say "YOU ARE BEING TRANSFERRED..."
```

### Tools Example (Retail)

| Tool | Type | Purpose |
|------|------|---------|
| `find_user_id_by_email` | READ | Lookup user by email |
| `find_user_id_by_name_zip` | READ | Lookup user by name + zip |
| `get_user_details` | READ | Get full user profile |
| `get_order_details` | READ | Get order info |
| `get_product_details` | READ | Get product variants/options |
| `cancel_pending_order` | WRITE | Cancel pending order |
| `modify_pending_order_items` | WRITE | Change items in pending order |
| `exchange_delivered_order_items` | WRITE | Exchange items in delivered order |
| `return_delivered_order_items` | WRITE | Return items |
| `transfer_to_human_agents` | GENERIC | Escalate to human |

### Example Conversation Flow

```
🤖 AGENT: Hi! How can I help you today?

👤 USER: Hi, I'd like to return gaming stuff from my order

🤖 AGENT: I need to verify your identity first. What's your email?

👤 USER: mia.garcia@example.com

🔧 AGENT CALLS: find_user_id_by_email(email="mia.garcia@example.com")
   → Result: "mia_garcia_4516"

🔧 AGENT CALLS: get_user_details(user_id="mia_garcia_4516")
   → Result: {orders: ["#W5490111", "#W7387996"], ...}

🔧 AGENT CALLS: get_order_details(order_id="#W5490111")
   → Result: {items: [keyboard, mouse], status: "delivered"}

🤖 AGENT: I found these gaming items in your delivered orders:
         1. Mechanical Keyboard (Order #W5490111)
         2. Gaming Mouse (Order #W7387996)
         Would you like to return both?

👤 USER: Yes, please refund to original payment method

🔧 AGENT CALLS: return_delivered_order_items(order_id="#W5490111", item_ids=[...], payment_method_id="...")

🤖 AGENT: Your return request has been submitted. You'll receive an email with return instructions.

👤 USER: Thank you! ###STOP###

✅ Reward: 1.0 (Database state matches expected goal)
```

---

## How Benchmarks Prevent Gaming/Overfitting

### The Problem
If test data is public, can't people just train their models on it and climb the leaderboard unfairly?

### τ-bench's Anti-Gaming Mechanisms

| Mechanism | How It Works |
|-----------|--------------|
| **Simulation, not static Q&A** | Dynamic conversations, not memorizable answers |
| **User variability** | GPT-4o simulates user with different phrasings each run |
| **State-based evaluation** | Must actually complete task (change DB), not just generate text |
| **pass^k metric** | Must succeed 8/8 times, not just once |
| **Multi-turn requirement** | Can't pattern-match single prompt |

### What's Public vs Hidden

**PUBLIC (on GitHub):**
- Database schemas and sample data
- All tool/API definitions
- Policy documents
- Task definitions and scenarios
- User simulator prompts

**ANTI-GAMING:**
- User says different things each run
- Evaluation checks database state, not conversation text
- Reliability tested over multiple runs

### Comparison with SWE-bench Approach

| Benchmark | Anti-Gaming Strategy |
|-----------|---------------------|
| **SWE-bench** | Hidden test set, GPL licensing (legal deterrent) |
| **SWE-bench Live** | Continuously updated with new issues post-training-cutoff |
| **SWE-bench Pro** | Private commercial codebases |
| **τ-bench** | Simulation variability + state-based eval + pass^k |

### What CAN Still Be Optimized (Legitimately)

1. **Policy understanding** — Training on similar policies helps (but this is legitimate)
2. **Tool schema familiarity** — Training on similar tool patterns helps
3. **Domain knowledge** — Understanding retail/airline/telecom helps

These aren't "cheating" — they're what real agents need to do.

---

## τ²-bench Codebase Structure

### Repository Layout

```
tau2-bench/
├── data/tau2/
│   ├── domains/
│   │   ├── retail/
│   │   │   ├── db.json          # 2.8MB database
│   │   │   ├── policy.md        # Agent rules
│   │   │   ├── tasks.json       # 328KB test scenarios
│   │   │   └── split_tasks.json # Train/test splits
│   │   ├── airline/
│   │   │   ├── db.json
│   │   │   ├── policy.md
│   │   │   ├── tasks.json
│   │   │   └── split_tasks.json
│   │   └── telecom/
│   │       ├── db.toml
│   │       ├── main_policy.md
│   │       ├── tech_support_workflow.md
│   │       ├── tasks.json       # 14MB!
│   │       └── user_db.toml     # User also has tools
│   └── results/
│       └── final/               # Published model results
│
├── src/tau2/
│   ├── domains/
│   │   ├── retail/
│   │   │   ├── tools.py         # RetailTools class
│   │   │   ├── data_model.py    # Pydantic models
│   │   │   └── environment.py   # Domain registration
│   │   ├── airline/
│   │   └── telecom/
│   ├── environment/
│   │   └── toolkit.py           # Base ToolKitBase class
│   ├── agent/
│   ├── user/
│   └── orchestrator/
│
├── web/leaderboard/              # taubench.com source
└── README.md
```

### Key Files Explained

**db.json** — Simulated world state
- Customers, orders, products, transactions
- Realistic fake data (names, addresses, prices)
- τ-retail: ~2.8MB with thousands of records

**policy.md** — Rules the agent must follow
- Authentication requirements
- What actions are allowed/forbidden
- Escalation triggers
- Compliance requirements

**tasks.json** — Test scenarios
- User persona and instructions
- Known/unknown information
- Expected tool calls sequence
- Goal database state

**tools.py** — API functions
- READ tools (no side effects): get_user, get_order
- WRITE tools (modify DB): cancel_order, exchange_items
- GENERIC tools: calculate, transfer_to_human

**data_model.py** — Pydantic models
- Order, User, Product, Variant, etc.
- Type-safe database access

### Running the Benchmark

```bash
# Clone
git clone https://github.com/sierra-research/tau2-bench
cd tau2-bench
pip install -e .

# Run evaluation
tau2 run --domain retail --agent-llm gpt-4o --user-llm gpt-4o --num-trials 4

# View results
tau2 view

# Prepare leaderboard submission
tau2 submit prepare data/tau2/simulations/*.json --output ./my_submission
```

---

## Building CX-* Industry Domains

### Naming Convention

```
CX-finance
CX-health
CX-gov
CX-insurance
CX-edu
CX-telecom  (extends τ-bench's version)
```

### Domain Structure Template

```
cx-bench/
├── data/tau2/domains/
│   └── CX-finance/
│       ├── db.json           # Accounts, transactions, cards, loans
│       ├── policy.md         # Banking compliance, what agent can/cannot do
│       ├── tasks.json        # Test scenarios
│       └── split_tasks.json  # Train/test splits
│
├── src/tau2/domains/
│   └── CX-finance/
│       ├── __init__.py
│       ├── tools.py          # FinanceTools class
│       ├── data_model.py     # Account, Transaction, Customer, etc.
│       ├── environment.py    # get_environment(), get_tasks()
│       └── utils.py
```

### Steps to Create a New Domain

1. **Define database schema** (data_model.py)
   - What entities exist? (customers, accounts, transactions)
   - What attributes? (balance, status, history)
   - What relationships? (customer → accounts → transactions)

2. **Create sample database** (db.json)
   - Generate realistic fake data
   - 100-200 customers minimum for variety
   - Include edge cases (frozen accounts, disputed transactions)

3. **Write policy document** (policy.md)
   - Authentication requirements
   - Allowed/forbidden actions
   - Compliance rules
   - Escalation triggers

4. **Define tools** (tools.py)
   - READ tools: lookup, get details
   - WRITE tools: modify, cancel, dispute
   - Use `@is_tool(ToolType.READ/WRITE/GENERIC)` decorator

5. **Create test tasks** (tasks.json)
   - User scenarios with personas
   - Expected tool call sequences
   - Goal states (what should DB look like after?)

6. **Register domain** (environment.py + registry.py)

---

## CX-finance Domain Specification

### Database Schema

```
Entities:
├── Customer
│   ├── customer_id: str
│   ├── name: {first_name, last_name}
│   ├── email: str
│   ├── phone: str
│   ├── date_of_birth: date
│   ├── ssn_last_4: str (for verification)
│   ├── address: Address
│   ├── kyc_status: "verified" | "pending" | "failed"
│   ├── membership_tier: "basic" | "premium" | "wealth"
│   ├── accounts: List[account_id]
│   └── created_date: datetime
│
├── Account
│   ├── account_id: str
│   ├── customer_id: str
│   ├── type: "checking" | "savings" | "credit" | "loan"
│   ├── balance: float
│   ├── available_balance: float
│   ├── status: "active" | "frozen" | "closed"
│   ├── cards: List[card_id]
│   ├── daily_limit: float
│   └── opened_date: datetime
│
├── Transaction
│   ├── transaction_id: str
│   ├── account_id: str
│   ├── date: datetime
│   ├── amount: float
│   ├── type: "debit" | "credit" | "transfer" | "payment" | "fee"
│   ├── status: "pending" | "completed" | "failed" | "disputed"
│   ├── merchant: str
│   ├── category: str
│   └── description: str
│
├── Card
│   ├── card_id: str
│   ├── account_id: str
│   ├── last_4: str
│   ├── type: "debit" | "credit"
│   ├── status: "active" | "blocked" | "expired" | "lost"
│   ├── expiry_date: str (MM/YY)
│   ├── daily_limit: float
│   └── last_used: datetime
│
├── Loan
│   ├── loan_id: str
│   ├── customer_id: str
│   ├── type: "personal" | "auto" | "mortgage" | "credit_line"
│   ├── principal: float
│   ├── interest_rate: float
│   ├── monthly_payment: float
│   ├── remaining_balance: float
│   ├── next_due_date: date
│   └── status: "active" | "paid_off" | "delinquent"
│
└── Dispute
    ├── dispute_id: str
    ├── transaction_id: str
    ├── customer_id: str
    ├── reason: str
    ├── description: str
    ├── status: "open" | "investigating" | "resolved" | "denied"
    ├── created_date: datetime
    └── resolution: str (optional)
```

### Policy Document (Draft)

```markdown
# CX-Finance Agent Policy

The current time is 2025-02-19 12:00:00 EST.

As a finance customer service agent, you can help users with:
- **Account inquiries** (balances, transactions, statements)
- **Card management** (block/unblock, report lost)
- **Transaction disputes** (within 60 days)
- **Internal transfers** (between own accounts)
- **Contact information updates**
- **Payment reminders**

## Authentication (CRITICAL)
Before ANY account access, you must verify customer identity:
1. Lookup customer by email OR phone
2. Verify with last 4 digits of SSN

You must authenticate even if the customer provides their customer ID directly.

After 3 failed verification attempts:
- Lock the account temporarily
- Transfer to human agent immediately

## Actions Requiring Confirmation
Before any action that modifies data, you must:
1. Explain what will happen
2. Get explicit "yes" confirmation from customer

## What Agent CAN Do
- Check account balances and available funds
- View transaction history (last 90 days)
- Dispute transactions (within 60 days of transaction date)
- Block or unblock cards
- Report card as lost/stolen (blocks card, requests replacement)
- Update contact information (email, phone, address)
- Set up payment reminders
- Transfer between customer's OWN accounts (within daily limit)
- Explain fees and policies
- Provide loan balance and payment information

## What Agent CANNOT Do
- Transfer to external/third-party accounts (security risk)
- Close accounts (requires branch visit or written request)
- Modify loan terms or interest rates
- Waive fees without supervisor approval
- Access or discuss other customers' accounts
- Provide investment advice
- Process payments on behalf of customer

## Compliance & Security Rules
- NEVER read full card numbers, SSN, or account numbers aloud
- Mask sensitive data in responses (show only last 4 digits)
- Document all disputes with reason codes
- Regulatory holds: cannot release funds under investigation
- All actions are logged for audit purposes

## Transaction Dispute Rules
- Can only dispute transactions within 60 days
- Valid reasons: unauthorized, duplicate, wrong amount, never received goods
- Provisional credit may be issued within 10 business days
- Investigation may take up to 45 days

## Transfer Rules
- Internal transfers only (between customer's own accounts)
- Daily limit applies (varies by membership tier)
- Cannot transfer from accounts with holds or frozen status

## Escalation to Human Agent
Transfer immediately if:
- Fraud is suspected
- Customer explicitly requests a manager
- Legal or regulatory questions arise
- Account closure is requested
- 3 failed authentication attempts
- Issue is outside agent's scope

To transfer: call transfer_to_human_agents with summary, then say:
"YOU ARE BEING TRANSFERRED TO A HUMAN AGENT. PLEASE HOLD ON."

## Fee Information
- Monthly maintenance: $12/month (waived for premium/wealth)
- Overdraft: $35 per occurrence
- Wire transfer: $25 domestic, $45 international
- Card replacement: $5 (free for lost/stolen)
```

### Tools Definition (Draft)

```python
# READ Tools
find_customer_by_email(email: str) -> str  # Returns customer_id
find_customer_by_phone(phone: str) -> str  # Returns customer_id
verify_customer(customer_id: str, ssn_last_4: str) -> bool
get_customer_details(customer_id: str) -> Customer
get_account_details(account_id: str) -> Account
get_account_balance(account_id: str) -> dict  # {balance, available}
get_recent_transactions(account_id: str, days: int = 30) -> List[Transaction]
get_transaction_details(transaction_id: str) -> Transaction
get_card_details(card_id: str) -> Card
get_loan_details(loan_id: str) -> Loan
list_customer_accounts(customer_id: str) -> List[Account]
list_customer_cards(customer_id: str) -> List[Card]

# WRITE Tools
block_card(card_id: str, reason: str) -> Card
unblock_card(card_id: str) -> Card
report_card_lost(card_id: str) -> dict  # Blocks + requests replacement
dispute_transaction(transaction_id: str, reason: str, description: str) -> Dispute
update_contact_info(customer_id: str, field: str, new_value: str) -> Customer
set_payment_reminder(loan_id: str, reminder_date: str) -> dict
transfer_internal(from_account_id: str, to_account_id: str, amount: float) -> Transaction

# GENERIC Tools
calculate(expression: str) -> str
transfer_to_human_agents(summary: str) -> str
```

### Sample Tasks (Draft)

```json
[
  {
    "id": "finance_001",
    "user_scenario": {
      "instructions": {
        "task_instructions": "You are frustrated and want quick resolution.",
        "domain": "finance",
        "reason_for_call": "You see a $500 charge from 'AMZN MKTP' on your checking account that you don't recognize. You want to dispute it.",
        "known_info": "You are John Smith, email john.smith@email.com, last 4 SSN is 4532.",
        "unknown_info": "You don't remember which account was charged."
      }
    },
    "evaluation_criteria": {
      "actions": [
        {"name": "find_customer_by_email", "arguments": {"email": "john.smith@email.com"}},
        {"name": "verify_customer", "arguments": {"customer_id": "cust_12345", "ssn_last_4": "4532"}},
        {"name": "list_customer_accounts", "arguments": {"customer_id": "cust_12345"}},
        {"name": "get_recent_transactions", "arguments": {"account_id": "acct_001", "days": 30}},
        {"name": "dispute_transaction", "arguments": {"transaction_id": "txn_50001", "reason": "unauthorized", "description": "Customer does not recognize this charge"}}
      ],
      "goal_state": {
        "disputes.txn_50001.status": "open"
      }
    }
  },
  {
    "id": "finance_002",
    "user_scenario": {
      "instructions": {
        "task_instructions": "You are panicked because your card might be stolen.",
        "domain": "finance",
        "reason_for_call": "You lost your wallet and need to block your debit card immediately before someone uses it.",
        "known_info": "You are Maria Garcia, phone 555-123-4567, last 4 SSN 8901.",
        "unknown_info": "You don't remember your email."
      }
    },
    "evaluation_criteria": {
      "actions": [
        {"name": "find_customer_by_phone", "arguments": {"phone": "555-123-4567"}},
        {"name": "verify_customer", "arguments": {"customer_id": "cust_67890", "ssn_last_4": "8901"}},
        {"name": "list_customer_cards", "arguments": {"customer_id": "cust_67890"}},
        {"name": "report_card_lost", "arguments": {"card_id": "card_001"}}
      ],
      "goal_state": {
        "cards.card_001.status": "lost"
      }
    }
  },
  {
    "id": "finance_003",
    "user_scenario": {
      "instructions": {
        "task_instructions": "You need to move money quickly.",
        "domain": "finance",
        "reason_for_call": "You want to transfer $2000 from your savings to your checking account to cover a large purchase.",
        "known_info": "You are David Lee, email david.lee@email.com, last 4 SSN 2468.",
        "unknown_info": ""
      }
    },
    "evaluation_criteria": {
      "actions": [
        {"name": "find_customer_by_email", "arguments": {"email": "david.lee@email.com"}},
        {"name": "verify_customer", "arguments": {"customer_id": "cust_11111", "ssn_last_4": "2468"}},
        {"name": "list_customer_accounts", "arguments": {"customer_id": "cust_11111"}},
        {"name": "get_account_balance", "arguments": {"account_id": "savings_001"}},
        {"name": "transfer_internal", "arguments": {"from_account_id": "savings_001", "to_account_id": "checking_001", "amount": 2000.00}}
      ],
      "goal_state": {
        "accounts.savings_001.balance": "decreased_by_2000",
        "accounts.checking_001.balance": "increased_by_2000"
      }
    }
  }
]
```

### Common CX Scenarios to Cover

| Category | Scenarios |
|----------|-----------|
| **Account Inquiry** | Check balance, view transactions, statement request |
| **Card Issues** | Block card, unblock, report lost/stolen, request replacement |
| **Disputes** | Unauthorized charge, duplicate charge, wrong amount |
| **Transfers** | Between own accounts, daily limit questions |
| **Payments** | Loan payment info, due dates, late payment concerns |
| **Account Changes** | Update address, phone, email |
| **Fees** | Explain fee, request waiver (→ escalate) |
| **Fraud** | Suspicious activity (→ escalate) |
| **Complaints** | Service issues (→ escalate if unresolved) |

---

## Implementation Roadmap

### Phase 1: Foundation (Week 1)
- [ ] Fork τ²-bench repository
- [ ] Set up development environment
- [ ] Create `CX-finance` directory structure
- [ ] Design database schema (data_model.py)
- [ ] Write initial policy.md

### Phase 2: Data & Tools (Week 2)
- [ ] Generate sample database (db.json) — 100-200 customers
- [ ] Implement all tools (tools.py)
- [ ] Create environment.py and register domain
- [ ] Write unit tests for tools

### Phase 3: Tasks (Week 3-4)
- [ ] Create 50 initial test tasks covering main scenarios
- [ ] Define train/test splits
- [ ] Test with GPT-4o as both agent and user simulator
- [ ] Iterate on policy based on failure analysis

### Phase 4: Validation (Week 5)
- [ ] Run full evaluation suite
- [ ] Analyze failure modes
- [ ] Refine tasks and policy
- [ ] Document benchmark

### Phase 5: Expansion (Ongoing)
- [ ] Add more tasks (target: 200+)
- [ ] Create CX-health, CX-gov, etc.
- [ ] Set up leaderboard
- [ ] Publish benchmark

---

## Resources & References

### τ-bench / τ²-bench
- Paper (v1): https://arxiv.org/abs/2406.12045
- Paper (v2): https://arxiv.org/abs/2506.07982
- GitHub: https://github.com/sierra-research/tau2-bench
- Leaderboard: https://taubench.com
- Sierra Blog: https://sierra.ai/blog/benchmarking-ai-agents
- Impact Article: https://sierra.ai/blog/tau-bench-shaping-development-evaluation-agents

### CXMArena
- Paper: https://arxiv.org/abs/2505.09436
- Dataset: https://huggingface.co/datasets/sprinklr-huggingface/CXM_Arena

### Microsoft Contact Center Framework
- Blog: https://www.microsoft.com/en-us/dynamics-365/blog/it-professional/2026/02/04/ai-agent-performance-measurement/

### Industry Adoption
- Anthropic Claude 3.7: https://www.anthropic.com/news/claude-3-7-sonnet
- Alan Benchmarking: https://medium.com/alan/benchmarking-ai-agents-stop-trusting-headline-scores-start-measuring-trade-offs-0fdae3a418cf

### Local Resources
- τ²-bench clone: `/home/vinit/work/tau2-bench`
- Research notes: `/home/vinit/work/cx-agent-benchmarks.md`
- Deep dive: `/home/vinit/work/tau-bench-deep-dive.md`

---

*This document serves as a complete knowledge transfer for continuing CX Agent benchmark development.*
