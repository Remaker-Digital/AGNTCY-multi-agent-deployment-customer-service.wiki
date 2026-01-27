# Accounts, Subscriptions & Cost Management

**Purpose:** Complete guide to accounts required for Phase 5 production deployment, with detailed cost analysis, scaling projections, and optimization strategies.

**Last Updated:** 2026-01-26

**Audience:** Technical operators and managers responsible for predicting and managing cloud costs.

**Budget:** $310-360/month (Phase 4-5), optimization target $200-250/month (Post Phase 5)

---

## Quick Reference: Sign-Up URLs

> **All source-of-record sign-up pages for Phase 5 deployment:**

| Service | Sign-Up URL | API Key Location | Free Tier |
|---------|-------------|------------------|-----------|
| **Azure Subscription** | [azure.microsoft.com/free](https://azure.microsoft.com/free) | Portal → Resource → Keys | $200 credit |
| **Azure OpenAI** | [portal.azure.com](https://portal.azure.com) + [aka.ms/oai/access](https://aka.ms/oai/access) | Portal → OpenAI → Keys and Endpoint | Pay-per-token |
| **Azure DevOps** | [dev.azure.com](https://dev.azure.com) | Project → Settings → Service connections | Free (5 users) |
| **Shopify Partners** | [shopify.com/partners](https://www.shopify.com/partners) | Partner Dashboard → Apps → API credentials | Free |
| **Zendesk** | [zendesk.com/register](https://www.zendesk.com/register) | Admin → APIs → Zendesk API | 14-day trial |
| **Mailchimp** | [mailchimp.com/signup](https://mailchimp.com/signup/) | Account → Extras → API keys | 250 contacts |
| **Google Analytics** | [analytics.google.com](https://analytics.google.com) | [console.cloud.google.com](https://console.cloud.google.com) → IAM → Service Accounts | Free |

---

## Table of Contents

1. [Quick Reference: Sign-Up URLs](#quick-reference-sign-up-urls)
2. [Executive Summary](#executive-summary)
3. [Required Accounts & Subscriptions](#required-accounts--subscriptions)
4. [Licensing Summary](#licensing-summary)
5. [Current Pricing Reference](#current-pricing-reference)
6. [Cost Breakdown by Category](#cost-breakdown-by-category)
7. [Cost Scaling Analysis](#cost-scaling-analysis)
8. [Usage Growth Projections](#usage-growth-projections)
9. [Configuration Options & Trade-offs](#configuration-options--trade-offs)
10. [Cost Optimization Strategies](#cost-optimization-strategies)
11. [Monitoring & Alerts](#monitoring--alerts)
12. [Cost Projection Calculator](#cost-projection-calculator)
13. [Risk Factors & Contingencies](#risk-factors--contingencies)
14. [Post Phase 5 Optimization Roadmap](#post-phase-5-optimization-roadmap)

---

## Executive Summary

### Budget Overview

| Phase | Monthly Budget | Status |
|-------|---------------|--------|
| Phase 1-3 (Local Development) | $0 | Complete |
| Phase 4-5 (Production) | $310-360 | Target |
| Post Phase 5 (Optimized) | $200-250 | Future goal |

### Cost Distribution (Phase 5)

```
┌────────────────────────────────────────────────────────────────┐
│                    Monthly Cost Distribution                   │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  Compute (27%)        ████████████░░░░░░░░░░░░░  $75-110       │
│  AI/ML (17%)          ██████░░░░░░░░░░░░░░░░░░░  $48-62        │
│  Data (17%)           ██████░░░░░░░░░░░░░░░░░░░  $36-65        │
│  Monitoring (12%)     █████░░░░░░░░░░░░░░░░░░░░  $32-43        │
│  Networking (10%)     ████░░░░░░░░░░░░░░░░░░░░░  $20-40        │
│  Events (6%)          ███░░░░░░░░░░░░░░░░░░░░░░  $12-25        │
│  Buffer (11%)         ████░░░░░░░░░░░░░░░░░░░░░  $35-45        │
│                                                                │
│  TOTAL: $310-360/month                                         │
└────────────────────────────────────────────────────────────────┘
```

### Key Cost Drivers

1. **Azure Container Instances** - 6 agents, scales with traffic
2. **Azure OpenAI** - Token usage scales linearly with conversations
3. **Cosmos DB** - Request Units scale with query volume
4. **Azure Monitor** - Log ingestion scales with trace volume

---

## Required Accounts & Subscriptions

### 1. Azure Accounts

#### Azure Subscription (Pay-As-You-Go)

| Attribute | Value |
|-----------|-------|
| **Type** | Pay-As-You-Go |
| **Purpose** | Host all Azure resources |
| **Monthly Cost** | $310-360 (all Azure services) |
| **Region** | East US (primary) |
| **Billing Cycle** | Monthly |

**Setup Requirements:**
- [ ] Create Azure account at [azure.microsoft.com](https://azure.microsoft.com)
- [ ] Enable Pay-As-You-Go billing
- [ ] Create Resource Group: `agntcy-prod-rg`
- [ ] Configure budget alerts (see [Monitoring & Alerts](#monitoring--alerts))
- [ ] Create Service Principal for Terraform automation

**Service Principal Setup:**
```bash
# Create Service Principal for Terraform
az ad sp create-for-rbac \
  --name "terraform-agntcy-prod" \
  --role "Contributor" \
  --scopes "/subscriptions/<subscription-id>/resourceGroups/agntcy-prod-rg"

# Store credentials in Azure Key Vault (not local files)
```

---

#### Azure DevOps Organization

| Attribute | Value |
|-----------|-------|
| **Type** | Free (up to 5 users) |
| **Purpose** | CI/CD pipelines, artifact storage |
| **Monthly Cost** | $0 |
| **URL** | `https://dev.azure.com/{your-org}` |

**Setup Requirements:**
- [ ] Create organization at [dev.azure.com](https://dev.azure.com)
- [ ] Create project: `agntcy-multi-agent`
- [ ] Configure service connection to Azure subscription
- [ ] Import `azure-pipelines.yml` from repository

---

### 2. Azure Services (Within Subscription)

#### Container Registry (Basic Tier)

| Attribute | Value |
|-----------|-------|
| **SKU** | Basic |
| **Storage** | 10 GB included |
| **Monthly Cost** | ~$5 |
| **Purpose** | Store agent container images |

**Cost Scaling:**
- Storage: $0.003/GB/day beyond 10 GB
- Build minutes: $0.0001/second (if using ACR Tasks)

**Optimization:** Delete unused images after 30 days (lifecycle policy)

---

#### Container Instances (6 Agents)

| Agent | vCPU | Memory | Monthly Cost (Est.) |
|-------|------|--------|---------------------|
| Intent Classification | 1 | 2 GB | $8-15 |
| Knowledge Retrieval | 1 | 2 GB | $8-15 |
| Response Generation | 1 | 2 GB | $8-15 |
| Escalation | 0.5 | 1 GB | $4-8 |
| Analytics | 0.5 | 1 GB | $4-8 |
| **Critic/Supervisor** | 1 | 2 GB | $8-15 |
| **NATS JetStream** | 1 | 2 GB | $10-20 |
| **TOTAL** | | | **$50-96** |

**Cost Scaling:**
- vCPU: $0.0000125/second ($0.045/hour, $32.85/month continuous)
- Memory: $0.0000125/GB/second ($0.045/GB/hour)
- Each additional instance: +$8-15/month per agent

**Key Insight:** Container Instances are billed per-second. Aggressive auto-scaling down to 0 instances during idle periods can reduce costs by 30-50%.

---

#### Cosmos DB (Serverless)

| Component | Purpose | Monthly Cost (Est.) |
|-----------|---------|---------------------|
| Core (SQL API) | Real-time data (orders, conversations) | $15-30 |
| Analytical Store | Metrics, historical data | Included |
| Vector Search (MongoDB API) | RAG embeddings | $5-10 |
| **TOTAL** | | **$20-40** |

**Cost Scaling:**
- Request Units: $0.25 per 1 million RUs
- Storage: $0.25/GB/month
- Serverless max: 5,000 RU/s burst

**Estimation Formula:**
```
Monthly RU Cost = (Avg RU/s) × 3600 × 24 × 30 × $0.00000025
Monthly RU Cost = (Avg RU/s) × $0.648

Example: 100 RU/s average = $64.80/month
Example: 20 RU/s average = $12.96/month (typical Phase 5)
```

**Key Insight:** Serverless mode eliminates idle costs but has higher per-RU pricing. Break-even with provisioned throughput is ~400 RU/s sustained.

---

#### Blob Storage + CDN

| Component | Purpose | Monthly Cost (Est.) |
|-----------|---------|---------------------|
| Storage (Hot tier) | Knowledge base, logs | $2-5 |
| CDN (Standard) | Static content delivery | $3-5 |
| **TOTAL** | | **$5-10** |

**Cost Scaling:**
- Storage: $0.0184/GB/month (Hot), $0.01/GB (Cool), $0.00099/GB (Archive)
- CDN egress: $0.087/GB (first 10 TB)
- Operations: $0.0004 per 10,000 operations

**Key Insight:** Knowledge base is ~75 documents (~1 MB). CDN caches for 1 hour, reducing origin requests by 80%+.

---

#### Azure Key Vault (Standard)

| Component | Purpose | Monthly Cost (Est.) |
|-----------|---------|---------------------|
| Secrets storage | API keys, connection strings | $0.50 |
| Secret operations | PII token mapping | $0.50-4.50 |
| **TOTAL** | | **$1-5** |

**Cost Scaling:**
- Secrets: $0.03 per 10,000 operations
- Keys: $0.03 per 10,000 operations
- Certificates: $3/certificate/month

**Estimation Formula:**
```
Monthly Key Vault Cost = (Secrets × $0.03/10K) + (Operations × $0.03/10K)

Example: 100 secrets, 500K operations/month
Cost = $0.30 + $1.50 = $1.80/month
```

---

#### Azure Functions (Consumption Plan)

| Component | Purpose | Monthly Cost (Est.) |
|-----------|---------|---------------------|
| Execution time | Event ingestion, cron jobs | $3-8 |
| Executions | Webhook handlers | $2-5 |
| **TOTAL** | | **$5-13** |

**Cost Scaling:**
- Executions: $0.20 per million executions (first 1M free)
- Execution time: $0.000016/GB-second
- Memory: Configurable 128 MB - 1.5 GB

**Estimation Formula:**
```
Monthly Functions Cost = (Executions - 1M) × $0.0000002 + (GB-seconds × $0.000016)

Example: 2M executions, 100K GB-seconds
Cost = (1M × $0.0000002) + (100K × $0.000016) = $0.20 + $1.60 = $1.80/month
```

**Key Insight:** First 1 million executions free. Event-driven architecture typically uses 500K-2M executions/month.

---

#### Application Gateway (Standard_v2)

| Component | Purpose | Monthly Cost (Est.) |
|-----------|---------|---------------------|
| Fixed cost | Gateway instance | $18-25 |
| Capacity units | Traffic processing | $2-15 |
| **TOTAL** | | **$20-40** |

**Cost Scaling:**
- Fixed: $0.025/hour (~$18.25/month)
- Capacity units: $0.008/CU/hour
- Data processed: $0.008/GB

**Key Insight:** Application Gateway has significant fixed cost. For lower traffic, consider Azure Front Door (consumption-based) or direct Container Instance exposure with TLS.

**Alternative (Lower Cost):**
- Skip Application Gateway, use Container Instance with TLS: Saves $20-40/month
- Trade-off: No WAF, no automatic failover, manual TLS management

---

#### Azure Monitor + Application Insights

| Component | Purpose | Monthly Cost (Est.) |
|-----------|---------|---------------------|
| Log Analytics (7-day retention) | Centralized logging | $5-10 |
| Application Insights | APM, tracing | $10-20 |
| Alerts | Cost and performance alerts | $0.10/alert rule |
| **TOTAL** | | **$15-30** |

**Cost Scaling:**
- Log ingestion: $2.30/GB
- Log retention: First 31 days free, then $0.10/GB/month
- Alert rules: $0.10/rule/month

**Estimation Formula:**
```
Monthly Log Cost = (Daily GB × 30) × $2.30

Example: 500 MB/day logs
Cost = (0.5 × 30) × $2.30 = $34.50/month (unoptimized)

With 50% sampling:
Cost = (0.25 × 30) × $2.30 = $17.25/month
```

**Key Insight:** Trace sampling (50% for successful conversations, 100% for errors) reduces log volume by 40-50%.

---

### 3. AI/ML Services

#### Azure OpenAI Service

| Model | Purpose | Cost per 1M Tokens | Est. Monthly Tokens | Est. Cost |
|-------|---------|-------------------|---------------------|-----------|
| GPT-4o-mini | Intent, Validation | $0.15 input, $0.60 output | 8M | $1.20-4.80 |
| GPT-4o | Response Generation | $2.50 input, $10.00 output | 15M | $37.50-150 |
| text-embedding-3-large | RAG embeddings | $0.13 | 3M | $0.39 |
| **TOTAL** | | | | **$39-155** |

**Realistic Phase 5 Estimate:** $48-62/month (conservative usage)

**Cost Scaling:**
- Linear with conversation volume
- Each conversation: ~500-1500 tokens (intent + validation + response)
- 1000 conversations/day = ~1M tokens/day = ~$3-10/day

**Estimation Formula:**
```
Daily Token Cost = (Conversations × Avg Tokens) × Token Price

Example: 500 conversations/day, 1000 tokens each
GPT-4o-mini (intent + validation): 500 × 300 × $0.00000015 = $0.02/day
GPT-4o (response): 500 × 700 × $0.0000025 = $0.88/day
Total: ~$0.90/day = ~$27/month
```

**Key Insight:** Response generation (GPT-4o) is 85% of AI costs. Caching common responses can reduce this by 30-50%.

---

#### Azure Content Safety API

| Component | Purpose | Monthly Cost (Est.) |
|-----------|---------|---------------------|
| Text moderation | Critic/Supervisor validation | $8-12 |
| **TOTAL** | | **$8-12** |

**Cost Scaling:**
- $1 per 1,000 text records (up to 1,000 characters each)
- Phase 5 estimate: 8,000-12,000 validations/month

**Key Insight:** Content Safety API is optional. GPT-4o-mini can perform similar validation at lower cost for most use cases.

---

### 4. Third-Party API Accounts

#### Shopify Partner Account with API Access

| Attribute | Value |
|-----------|-------|
| **Type** | Partner Program (Free) |
| **Purpose** | Order, product, inventory, customer APIs |
| **Monthly Cost** | $0 |
| **Setup URL** | [shopify.com/partners](https://www.shopify.com/partners) |
| **License** | [Shopify API License and Terms of Use](https://www.shopify.com/legal/api-terms) |

**What's Included (Free):**
- Unlimited Development Stores (for building, testing, demos)
- Admin API access (REST and GraphQL)
- Storefront API access (customer-facing queries)
- Webhook subscriptions (orders, inventory, customers, fulfillments)
- Partner Dashboard for app and store management
- Revenue share exemption on first $1M lifetime revenue (as of Jan 2025)

**API Access Details:**

| API | Access Level | Rate Limits | Authentication |
|-----|--------------|-------------|----------------|
| **Admin API (GraphQL)** | Full | 1,000 cost points/min | OAuth 2.0 or Access Token |
| **Admin API (REST)** | Full | 40 requests/sec (2 req/sec leaky bucket) | API Key + Password or Access Token |
| **Storefront API** | Public | 1,000 requests/min | Storefront Access Token |
| **Partner API** | Partner-level | 4 requests/sec | Partner API token |

**Required API Scopes for This Project:**

| Scope | Purpose | Agent Using It |
|-------|---------|----------------|
| `read_orders` | Retrieve order status, history | Response Generation |
| `read_products` | Product catalog queries | Knowledge Retrieval |
| `read_customers` | Customer lookup | Response Generation |
| `read_inventory` | Stock availability | Knowledge Retrieval |
| `write_orders` (optional) | Order modifications | Escalation (if automated) |

**Credential Types:**

| Credential | Use Case | Storage Location |
|------------|----------|------------------|
| **API Key** | Admin API (private apps) | Azure Key Vault |
| **API Secret Key** | Admin API authentication | Azure Key Vault |
| **Access Token** | Custom app OAuth flow | Azure Key Vault |
| **Storefront Access Token** | Public API queries | Can be in config (public) |
| **Webhook Secret** | Verify webhook signatures | Azure Key Vault |

**Setup Requirements:**
- [ ] Create Partner account at [shopify.com/partners](https://www.shopify.com/partners)
- [ ] Create Development Store (Settings → Stores → Add store)
- [ ] Create a Custom App (Settings → Apps and sales channels → Develop apps)
- [ ] Configure API scopes: `read_orders`, `read_products`, `read_customers`, `read_inventory`
- [ ] Install app to generate Access Token
- [ ] Store credentials in Azure Key Vault:
  - `SHOPIFY_STORE_URL` (e.g., `your-store.myshopify.com`)
  - `SHOPIFY_ACCESS_TOKEN`
  - `SHOPIFY_WEBHOOK_SECRET`
- [ ] Configure webhooks for event-driven architecture:
  - `orders/create`, `orders/updated`, `orders/fulfilled`
  - `inventory_levels/update`
  - `customers/create`, `customers/update`

**Webhook Configuration:**

| Event | Endpoint | Purpose |
|-------|----------|---------|
| `orders/create` | `/webhooks/shopify/orders` | Trigger order confirmation flow |
| `orders/updated` | `/webhooks/shopify/orders` | Update order status in conversations |
| `orders/fulfilled` | `/webhooks/shopify/orders` | Notify customer of shipment |
| `inventory_levels/update` | `/webhooks/shopify/inventory` | Update product availability |

**Important Licensing Notes:**
- API access is free with no per-call charges
- Rate limits are enforced (throttling, not billing)
- Must comply with [Shopify API Terms](https://www.shopify.com/legal/api-terms)
- Customer data must be handled per Shopify's privacy requirements
- App must be listed in Shopify App Store for production (unless private/custom app)

**Development vs. Production:**

| Environment | Store Type | Cost | Notes |
|-------------|-----------|------|-------|
| Development | Development Store | $0 | Unlimited, cannot process real payments |
| Testing | Development Store | $0 | Use test data, fake orders |
| Production | Live Merchant Store | Varies by merchant | Requires merchant installation |

**For This Project (Phase 4-5):**
- Use Development Store for all testing and demos
- No merchant store required (educational project)
- If deploying for real merchant: they provide their own Shopify store

---

#### Zendesk Account

| Option | Type | Monthly Cost | Recommendation |
|--------|------|--------------|----------------|
| **Sandbox** | Partner/Developer | $0 | Recommended for testing |
| **Trial** | 14-day free | $0 | Short-term only |
| **Team** | Paid (per agent) | $19-49 | If trial expires |

**Setup Requirements:**
- [ ] Request Sandbox account (preferred) or start Trial
- [ ] Generate API token
- [ ] Store token in Azure Key Vault
- [ ] Configure webhooks (ticket events, satisfaction ratings)

**Cost Impact:** If Zendesk paid plan required, reduce Azure budget by $19-49 to stay within $360 ceiling.

---

#### Mailchimp Account

| Attribute | Value |
|-----------|-------|
| **Type** | Free Plan |
| **Limits** | 500 contacts, 1,000 sends/month |
| **Monthly Cost** | $0 |
| **Upgrade** | $13/month (Essentials, 500+ contacts) |

**Setup Requirements:**
- [ ] Create free account
- [ ] Generate API key
- [ ] Store key in Azure Key Vault
- [ ] Create audience for subscribers

---

#### Google Analytics 4

| Attribute | Value |
|-----------|-------|
| **Type** | Free |
| **Purpose** | Customer behavior tracking |
| **Monthly Cost** | $0 |

**Setup Requirements:**
- [ ] Create GA4 property
- [ ] Create Service Account in Google Cloud Console
- [ ] Download JSON credentials
- [ ] Store credentials in Azure Key Vault

---

### 5. Development & CI/CD Tools

| Tool | Type | Purpose | Cost |
|------|------|---------|------|
| **Terraform** | Open Source | Infrastructure-as-Code | $0 |
| **Azure CLI** | Free | Resource management | $0 |
| **GitHub CLI (gh)** | Free | Issue management | $0 |
| **Docker Desktop** | Free (personal) | Local containers | $0 |
| **Python 3.12+** | Open Source | AGNTCY SDK runtime | $0 |
| **VS Code** | Free | IDE | $0 |

---

### 6. Security & Scanning Tools

| Tool | Type | Purpose | Cost |
|------|------|---------|------|
| **Dependabot** | GitHub (free) | Dependency updates | $0 |
| **Snyk** | Free tier | Vulnerability scanning | $0 |
| **OWASP ZAP** | Open Source | Web security scanning | $0 |
| **git-secrets** | Open Source | Pre-commit secret detection | $0 |
| **detect-secrets** | Open Source | Secret scanning | $0 |

---

## Licensing Summary

### Complete License Inventory

This section documents all licenses and entitlements required for Phase 5 deployment.

#### Open Source Components (Free, No Commercial Restrictions)

| Component | License | Commercial Use | Notes |
|-----------|---------|----------------|-------|
| **Python 3.12+** | PSF License | ✅ Unlimited | Python Software Foundation License |
| **FastAPI** | MIT License | ✅ Unlimited | Web framework for mock APIs |
| **pytest** | MIT License | ✅ Unlimited | Testing framework |
| **OpenTelemetry** | Apache 2.0 | ✅ Unlimited | Observability instrumentation |
| **NATS Server** | Apache 2.0 | ✅ Unlimited | Event messaging |
| **Locust** | MIT License | ✅ Unlimited | Load testing |
| **Playwright** | Apache 2.0 | ✅ Unlimited | Browser automation |

#### Source-Available (Commercial Restrictions Apply)

| Component | License | Commercial Use | Notes |
|-----------|---------|----------------|-------|
| **Terraform** | BSL 1.1 (BUSL) | ✅ Allowed* | *Cannot compete with HashiCorp Cloud. Allowed for internal IaC. HashiCorp announced OSS discontinuation after July 2025. Consider [OpenTofu](https://opentofu.org/) fork (MPL 2.0) as alternative. |
| **AGNTCY SDK** | Proprietary | ⚠️ Check License | Verify current license at [agntcy.dev](https://agntcy.dev). Commercial terms may apply. |

#### Commercial Subscriptions Required

| Component | License Type | Tier Required | Monthly Cost | Notes |
|-----------|-------------|---------------|--------------|-------|
| **Azure Subscription** | Pay-As-You-Go | Standard | ~$260-320 | All Azure services |
| **Azure OpenAI** | Azure AI Services Agreement | Standard | ~$48-62 | Within Azure subscription |
| **Docker Desktop** | Docker Subscription | Personal (Free) | $0 | Free for <250 employees AND <$10M revenue. Otherwise $9-21/user/month required. |

#### Third-Party API Accounts

| Service | Account Type | Tier | Monthly Cost | API Limits |
|---------|-------------|------|--------------|------------|
| **Shopify** | Partner Program | Development Store | $0 | 1,000 GraphQL points/min, 40 REST calls/sec |
| **Zendesk** | Sandbox/Trial | Developer | $0 | 10 requests/second. Sandbox unlimited, Trial 14 days. |
| **Mailchimp** | Marketing | Free Plan | $0 | 250 contacts (Feb 2026+), 500 sends/month |
| **Google Analytics 4** | Standard | Free | $0 | 50,000 requests/project/day, 10 queries/sec/IP |

#### Development Tools (Free)

| Tool | License | Notes |
|------|---------|-------|
| **VS Code** | MIT License | Free and open source |
| **Azure CLI** | MIT License | Free |
| **GitHub CLI** | MIT License | Free |
| **git-secrets** | Apache 2.0 | Pre-commit hook |
| **Dependabot** | GitHub Feature | Free with GitHub |
| **OWASP ZAP** | Apache 2.0 | Security scanning |

### License Compliance Checklist

- [ ] Verify Docker Desktop license eligibility (<250 employees AND <$10M revenue)
- [ ] Review AGNTCY SDK license terms for commercial deployment
- [ ] If using Terraform 1.6+, confirm BSL 1.1 compliance (no competing cloud service)
- [ ] Ensure Zendesk Sandbox account (not Trial) for long-term testing
- [ ] Confirm Mailchimp free plan meets contact limits (250 contacts)

---

## Current Pricing Reference

**Pricing as of:** January 2026 (verify at official sources before deployment)

### Azure OpenAI Service

| Model | Input (per 1M tokens) | Output (per 1M tokens) | Use Case |
|-------|----------------------|------------------------|----------|
| **GPT-4o** | $2.50 | $10.00 | Response generation |
| **GPT-4o (Batch)** | $1.25 | $5.00 | Batch processing |
| **GPT-4o-mini** | $0.15 | $0.60 | Intent, validation, critic |
| **text-embedding-3-large** | $0.13 | N/A | RAG embeddings |

*Source: [Azure OpenAI Pricing](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/openai-service/)*

**Provisioned Throughput Units (PTU):**
- GPT-4o-mini: $1/hour ($260/month minimum)
- PTU recommended only for >$500/month token usage

### Azure Container Instances

| Resource | Price | Unit | Notes |
|----------|-------|------|-------|
| **vCPU** | $0.0000125 | per second | ~$0.045/hour, ~$32.85/month continuous |
| **Memory** | $0.0000125 | per GB/second | ~$0.045/GB/hour |
| **Windows** | Additional charge | per second | Linux recommended |

*Source: [Azure Container Instances Pricing](https://azure.microsoft.com/en-us/pricing/details/container-instances/)*

**Per-Agent Monthly Estimate (Linux):**
| Size | vCPU | Memory | 24/7 Cost | With 16hr/day Shutdown |
|------|------|--------|-----------|------------------------|
| Small | 0.5 | 1 GB | $16.50 | $11.00 |
| Standard | 1.0 | 2 GB | $33.00 | $22.00 |
| Large | 2.0 | 4 GB | $66.00 | $44.00 |

### Azure Cosmos DB (Serverless)

| Component | Price | Notes |
|-----------|-------|-------|
| **Request Units** | $0.25 per 1M RUs | No minimum, pay-per-request |
| **Storage** | $0.25/GB/month | Data + index storage |
| **Continuous Backup** | Included | Point-in-time restore |

*Source: [Azure Cosmos DB Pricing](https://azure.microsoft.com/en-us/pricing/details/cosmos-db/)*

**Estimated Monthly Cost by RU Usage:**
| Avg RU/s | Monthly RUs | Cost |
|----------|-------------|------|
| 10 | 26M | $6.50 |
| 50 | 130M | $32.50 |
| 100 | 259M | $64.75 |
| 400 | 1,036M | $259.00 |

*Break-even with provisioned (400 RU/s): ~$24/month. Use serverless if avg <100 RU/s.*

### Azure Monitor & Application Insights

| Component | Price | Notes |
|-----------|-------|-------|
| **Log ingestion** | $2.30/GB | Pay-as-you-go |
| **Log retention** | First 31 days free, then $0.10/GB/month | |
| **Commitment tier (100 GB/day)** | 30% discount | Not recommended for this project |
| **Alert rules** | $0.10/rule/month | |
| **Sampling** | Reduces cost proportionally | 50% sample = 50% cost |

*Source: [Azure Monitor Pricing](https://azure.microsoft.com/en-us/pricing/details/monitor/)*

### Third-Party Service Pricing

#### Shopify Partner Program & API Access
| Feature | Free Tier (Partner Program) | Notes |
|---------|----------------------------|-------|
| Development stores | Unlimited | For building, testing, demos |
| Admin API (GraphQL) | 1,000 cost points/min | Per-app per-store |
| Admin API (REST) | 40 requests/sec | Leaky bucket algorithm |
| Storefront API | 1,000 requests/min | Public queries |
| Partner API | 4 requests/sec | Partner dashboard data |
| Webhooks | Unlimited subscriptions | Per-topic per-store |
| Cost | **$0** | No per-call charges |

**Production Merchant Stores (if deploying for real clients):**
| Shopify Plan | Monthly Cost | API Access | Notes |
|--------------|--------------|------------|-------|
| Basic | $39 | Standard limits | Small businesses |
| Shopify | $105 | Standard limits | Growing businesses |
| Advanced | $399 | Higher limits | Scaling businesses |
| Plus | $2,000+ | Highest limits | Enterprise |

*Note: For this educational project, only Development Store (free) is needed.*

*Source: [Shopify Partner Program](https://www.shopify.com/partners), [Shopify API Limits](https://shopify.dev/docs/api/usage/limits)*

#### Zendesk
| Plan | Monthly Cost (per agent) | Sandbox | API Rate Limit |
|------|-------------------------|---------|----------------|
| **Sandbox** | $0 | ✅ Unlimited | 10 req/sec |
| Trial | $0 (14 days) | ❌ | 10 req/sec |
| Team | $19 | ❌ | 10 req/sec |
| Professional | $55 | Standard | 10 req/sec |
| Enterprise | $115+ | Premium | 10 req/sec |

*Source: [Zendesk Pricing](https://www.zendesk.com/pricing/)*

**Recommendation:** Request Sandbox account from Zendesk Partner Program. If unavailable, Team plan ($19) fits budget.

#### Mailchimp (Effective February 2026)
| Plan | Contacts | Monthly Sends | Automation | Cost |
|------|----------|---------------|------------|------|
| **Free** | 250 | 500 | ❌ | $0 |
| Essentials | 500+ | 5,000+ | ✅ | $13+ |
| Standard | 500+ | 6,000+ | ✅ | $20+ |

*Source: [Mailchimp Pricing](https://mailchimp.com/pricing/)*

**Note:** Free plan limits dropped significantly in Feb 2026. If >250 contacts needed, budget $13-20/month.

#### Google Analytics 4
| Component | Free Tier | GA4 360 |
|-----------|-----------|---------|
| API requests/project/day | 50,000 | ~500,000 |
| Queries/sec/IP | 10 | Higher |
| Properties | Unlimited | Unlimited |
| Cost | **$0** | ~$150,000/year |

*Source: [GA4 API Quotas](https://developers.google.com/analytics/devguides/reporting/data/v1/quotas)*

#### Docker Desktop
| Tier | Price | Requirements |
|------|-------|--------------|
| **Personal** | $0 | <250 employees AND <$10M revenue |
| Pro | $9/user/month | Individuals or small teams |
| Team | $15/user/month | Teams with shared resources |
| Business | $21/user/month | Enterprise features, SSO |

*Source: [Docker Pricing](https://www.docker.com/pricing/)*

**Note:** If your organization exceeds 250 employees OR $10M revenue, Docker Desktop requires a paid subscription ($9-21/user/month).

---

## Usage Growth Projections

### Baseline Assumptions (Phase 5 Launch)

| Metric | Month 1 | Month 3 | Month 6 | Month 12 |
|--------|---------|---------|---------|----------|
| Daily conversations | 100 | 300 | 700 | 1,500 |
| Monthly conversations | 3,000 | 9,000 | 21,000 | 45,000 |
| Avg tokens/conversation | 1,200 | 1,100 | 1,000 | 900 |
| Monthly tokens (M) | 3.6 | 9.9 | 21.0 | 40.5 |
| Cosmos DB RU/s (avg) | 15 | 40 | 80 | 150 |
| Log ingestion (GB/day) | 0.3 | 0.6 | 1.2 | 2.0 |

### Projected Monthly Costs by Growth Stage

```
Cost Projection: Phase 5 Launch through Month 12

$700 ┤                                              ╭── M12: $580
     │                                           ╭──╯   (over budget)
$600 ┤                                        ╭──╯
     │                                     ╭──╯
$500 ┤                                  ╭──╯
     │                               ╭──╯
$400 ┤                            ╭──╯
     ├────────────────────────────╯─────────────── Budget: $360
$350 ┤                    ╭────────╯
$300 ┤              ╭─────╯
     │           ╭──╯
$250 ┤        ╭──╯
     │     ╭──╯
$200 ┤──╭──╯
     │ ╭╯
$150 ┼─┴──┼────┼────┼────┼────┼────┼────┼────┼────┼────┼───
        M1   M2   M3   M4   M5   M6   M7   M8   M9  M10  M12
```

| Month | Conversations/day | AI Cost | Compute | Data | Monitor | **Total** | Status |
|-------|-------------------|---------|---------|------|---------|-----------|--------|
| 1 | 100 | $25 | $65 | $25 | $20 | **$210** | ✅ Under budget |
| 2 | 150 | $32 | $70 | $28 | $22 | **$245** | ✅ Under budget |
| 3 | 300 | $48 | $80 | $35 | $28 | **$295** | ✅ Under budget |
| 4 | 400 | $58 | $85 | $40 | $32 | **$330** | ✅ Under budget |
| 5 | 500 | $68 | $90 | $45 | $35 | **$355** | ⚠️ Near limit |
| 6 | 700 | $88 | $100 | $55 | $42 | **$410** | ❌ Over budget |
| 9 | 1,000 | $115 | $120 | $70 | $55 | **$495** | ❌ Optimize needed |
| 12 | 1,500 | $155 | $150 | $90 | $70 | **$580** | ❌ Optimize needed |

### Cost Mitigation Triggers

| Trigger | Threshold | Action | Expected Savings |
|---------|-----------|--------|------------------|
| **Monthly cost >$300** | ~400 conv/day | Enable response caching | 15-25% AI cost |
| **Monthly cost >$330** | ~500 conv/day | Reduce container sizes, night shutdown | 20-30% compute |
| **Monthly cost >$360** | ~600 conv/day | Switch GPT-4o → GPT-4o-mini for responses | 50-70% AI cost |
| **Monthly cost >$400** | ~800 conv/day | Implement aggressive caching, merge agents | 30-40% total |

### Break-Even Analysis: When to Optimize

| Optimization | Implementation Cost | Monthly Savings | Break-even |
|--------------|---------------------|-----------------|------------|
| Response caching (Redis) | 8-16 hours dev | $15-30 | 2-3 months |
| Night shutdown automation | 4-8 hours dev | $20-35 | 1-2 months |
| Model downgrade (4o → mini) | 2-4 hours testing | $30-60 | Immediate |
| Agent consolidation | 16-24 hours dev | $25-40 | 3-4 months |

### Seasonal Adjustments

E-commerce traffic varies seasonally. Plan for these multipliers:

| Period | Traffic Multiplier | Cost Impact |
|--------|-------------------|-------------|
| January-February | 0.7x | -15-20% |
| March-October | 1.0x (baseline) | 0% |
| November (pre-holiday) | 1.5x | +25-35% |
| December (holiday peak) | 2.0-2.5x | +50-80% |

**Holiday Season Warning:** At 2x baseline traffic, monthly cost could reach $500-650. Plan for:
1. Temporary budget increase ($450-500)
2. Aggressive caching during peak
3. Model downgrade if needed
4. Auto-scale limits to prevent runaway costs

---

## Cost Breakdown by Category

### Detailed Monthly Cost Table

| Category | Service | Low Est. | High Est. | Notes |
|----------|---------|----------|-----------|-------|
| **Compute** | | | | |
| | Container Instances (6 agents) | $50 | $80 | 1-3 instances each |
| | Azure Functions | $5 | $10 | Event ingestion |
| | Container Registry | $5 | $5 | Basic tier |
| | **Subtotal** | **$60** | **$95** | |
| **Data** | | | | |
| | Cosmos DB Serverless | $20 | $40 | SQL + Vector |
| | Blob Storage + CDN | $5 | $10 | Knowledge base |
| | Key Vault | $1 | $5 | Secrets + PII tokens |
| | **Subtotal** | **$26** | **$55** | |
| **AI/ML** | | | | |
| | Azure OpenAI | $40 | $55 | GPT-4o, 4o-mini, embeddings |
| | Content Safety API | $8 | $12 | Optional |
| | **Subtotal** | **$48** | **$67** | |
| **Networking** | | | | |
| | Application Gateway | $20 | $40 | Standard_v2 |
| | Egress | $0 | $5 | Data transfer |
| | **Subtotal** | **$20** | **$45** | |
| **Monitoring** | | | | |
| | Log Analytics | $5 | $10 | 7-day retention |
| | Application Insights | $10 | $20 | APM, tracing |
| | Alert rules | $1 | $3 | 10-30 rules |
| | **Subtotal** | **$16** | **$33** | |
| **Events** | | | | |
| | NATS (Container Instance) | $10 | $20 | Included in compute |
| | Event storage | $2 | $5 | JetStream disk |
| | **Subtotal** | **$12** | **$25** | |
| **GRAND TOTAL** | | **$182** | **$320** | |
| **Buffer (15%)** | | **$27** | **$48** | Spike protection |
| **TOTAL WITH BUFFER** | | **$209** | **$368** | |

**Target Range:** $310-360/month (with buffer for cost spikes)

---

## Cost Scaling Analysis

### Scaling Factors

Understanding how costs scale with usage is critical for budget planning.

#### 1. Conversation Volume

| Daily Conversations | AI Cost | Compute Cost | Data Cost | Total Monthly |
|--------------------|---------|--------------|-----------|---------------|
| 100 | $15 | $60 | $25 | ~$210 |
| 500 | $35 | $70 | $30 | ~$270 |
| 1,000 | $55 | $85 | $40 | ~$330 |
| 2,000 | $95 | $110 | $55 | ~$420 |
| 5,000 | $200 | $180 | $85 | ~$650 |

**Key Insight:** AI costs scale linearly. Compute scales step-wise (add instances). Data scales sub-linearly (caching helps).

---

#### 2. Agent Instance Scaling

| Scenario | Instances | Monthly Cost | When to Use |
|----------|-----------|--------------|-------------|
| **Minimum** | 1 per agent (6 total) | $50-60 | <200 conversations/day |
| **Standard** | 2 per agent (12 total) | $100-120 | 200-1000 conversations/day |
| **High** | 3 per agent (18 total) | $150-180 | 1000+ conversations/day |

**Auto-Scale Trigger Points:**
- Scale up: CPU > 70% for 5 minutes
- Scale down: CPU < 30% for 10 minutes

---

#### 3. Token Usage Scaling

| Usage Level | Daily Tokens | Monthly Cost | Use Case |
|-------------|--------------|--------------|----------|
| Low | 100K | $15-20 | Testing, low traffic |
| Medium | 500K | $35-50 | Typical Phase 5 |
| High | 2M | $100-150 | High traffic, verbose responses |
| Very High | 5M+ | $250+ | Requires optimization |

**Cost Drivers:**
- Response length: Longer responses = more tokens
- Retry rate: Critic/Supervisor rejections = regeneration = 2-3x tokens
- Caching: Cache hits = $0 additional cost

---

#### 4. Cosmos DB RU Scaling

| RU/s Average | Monthly Cost | Use Case |
|--------------|--------------|----------|
| 10 | $6.50 | Very low traffic |
| 50 | $32 | Typical Phase 5 |
| 100 | $65 | High traffic |
| 400+ | $260+ | Consider provisioned mode |

**Serverless vs. Provisioned Break-Even:**
- Serverless: Better for <400 RU/s average
- Provisioned: Better for >400 RU/s sustained

---

### Cost Projection Chart

```
Monthly Cost vs. Daily Conversations

$700 ┤                                          ╭─
     │                                       ╭──╯
$600 ┤                                    ╭──╯
     │                                 ╭──╯
$500 ┤                              ╭──╯
     │                           ╭──╯
$400 ┤                        ╭──╯
     │                     ╭──╯           ← Budget ceiling ($360)
$350 ┤─────────────────────╯──────────────────────────
$300 ┤              ╭──────╯
     │           ╭──╯
$250 ┤        ╭──╯
     │     ╭──╯
$200 ┤──╭──╯
     │╭─╯
$150 ┼────┼────┼────┼────┼────┼────┼────┼────┼────┼───
     0   100  200  500  800  1K   1.5K  2K   3K   5K
                    Daily Conversations
```

**Interpretation:**
- 0-800 conversations/day: Comfortably within budget
- 800-1200 conversations/day: Near budget ceiling, optimize recommended
- 1200+ conversations/day: Exceeds budget, requires optimization or budget increase

---

## Configuration Options & Trade-offs

### Decision Matrix

Each configuration option has cost, performance, and complexity trade-offs.

---

### 1. Container Instance Size

| Option | vCPU | Memory | Cost/Month | Performance | Recommendation |
|--------|------|--------|------------|-------------|----------------|
| **Minimal** | 0.5 | 1 GB | $4-8 | Limited, may throttle | Analytics, Escalation only |
| **Standard** | 1 | 2 GB | $8-15 | Good for most agents | Intent, Knowledge, Response, Critic |
| **Enhanced** | 2 | 4 GB | $16-30 | High throughput | Only if needed |

**Trade-off:** Smaller instances save ~$40/month but may cause latency spikes during traffic bursts.

**Recommendation:** Start with Standard, monitor CPU/memory, downsize if <50% utilization sustained.

---

### 2. Cosmos DB Mode

| Option | Cost Model | Monthly Est. | Best For |
|--------|------------|--------------|----------|
| **Serverless** | Per-RU consumed | $20-65 | Variable traffic, <400 RU/s avg |
| **Provisioned (400 RU/s)** | Fixed + burst | $24 fixed | Predictable traffic, >400 RU/s |
| **Provisioned (Autoscale)** | Min + scale | $24-240 | Unpredictable spikes |

**Trade-off:** Serverless has no minimum cost but higher per-RU price. Provisioned requires capacity planning but lower per-RU cost.

**Recommendation:** Use Serverless for Phase 5. Switch to Provisioned (Autoscale) if sustained >400 RU/s.

---

### 3. Application Gateway vs. Alternatives

| Option | Monthly Cost | Features | Trade-off |
|--------|--------------|----------|-----------|
| **Application Gateway (Standard_v2)** | $20-40 | WAF, SSL offload, autoscaling | Higher fixed cost |
| **Azure Front Door (Consumption)** | $5-15 | Global CDN, SSL, rules | Per-request pricing |
| **Direct Container + TLS** | $0 | Basic TLS only | No WAF, manual cert renewal |

**Trade-off:** Application Gateway provides enterprise security (WAF) but costs $20-40/month fixed. Direct exposure saves money but increases security risk.

**Recommendation:** Use Application Gateway for production. Consider Front Door if global distribution needed.

---

### 4. Log Retention Period

| Option | Retention | Monthly Cost | Use Case |
|--------|-----------|--------------|----------|
| **7 days** | 1 week | $5-10 | Cost-optimized, recent debugging only |
| **30 days** | 1 month | $15-25 | Standard, compliance needs |
| **90 days** | 3 months | $30-50 | Audit, compliance, long investigations |

**Trade-off:** Longer retention enables historical analysis but increases storage costs linearly.

**Recommendation:** Use 7-day retention for Phase 5. Export critical traces to Blob Storage (cold tier) for long-term archive.

---

### 5. Trace Sampling Rate

| Option | Sample Rate | Monthly Cost Impact | Coverage |
|--------|-------------|---------------------|----------|
| **Full** | 100% | $15-25 | All conversations traced |
| **Standard** | 50% | $8-15 | Half of successful conversations |
| **Optimized** | 10% success, 100% errors | $5-10 | Errors + sample of success |

**Trade-off:** Lower sampling reduces cost but may miss edge cases. Always sample 100% of errors/escalations.

**Recommendation:** Use "Optimized" sampling (10% success, 100% errors/escalations).

---

### 6. AI Model Selection

| Scenario | Model Mix | Monthly Est. | Quality |
|----------|-----------|--------------|---------|
| **Cost Optimized** | GPT-4o-mini everywhere | $15-25 | Good, may miss nuance |
| **Quality Optimized** | GPT-4o everywhere | $150-250 | Best, expensive |
| **Balanced (Recommended)** | 4o-mini (intent, validation) + 4o (response) | $48-62 | Best value |

**Trade-off:** GPT-4o produces better customer-facing responses but costs 15x more per token than GPT-4o-mini.

**Recommendation:** Use balanced approach. Monitor CSAT; if >4.0/5.0, consider switching more tasks to GPT-4o-mini.

---

### 7. Zendesk Account Type

| Option | Monthly Cost | Duration | Recommendation |
|--------|--------------|----------|----------------|
| **Sandbox** | $0 | Unlimited | Best for testing |
| **Trial** | $0 | 14 days | Short-term only |
| **Team (1 agent)** | $19 | Ongoing | If sandbox unavailable |
| **Professional** | $49 | Ongoing | If advanced features needed |

**Trade-off:** Paid Zendesk reduces Azure budget headroom.

**Recommendation:** Request Sandbox first. If unavailable, reduce Azure Functions or Container sizes to accommodate $19-49/month.

---

## Cost Optimization Strategies

### Quick Wins (Implement Immediately)

| Strategy | Monthly Savings | Effort | Impact |
|----------|-----------------|--------|--------|
| 7-day log retention (not 30) | $10-15 | Low | Medium |
| 50% trace sampling | $5-10 | Low | Low |
| Night shutdown (2am-6am ET) | $15-25 | Medium | Medium |
| GPT-4o-mini for validation | $10-20 | Low | Low |
| **Total Quick Wins** | **$40-70** | | |

---

### Medium-Term Optimizations (Month 1-3)

| Strategy | Monthly Savings | Effort | Impact |
|----------|-----------------|--------|--------|
| Response caching (common queries) | $10-30 | Medium | Medium |
| Right-size Container Instances | $10-20 | Medium | Low |
| Cosmos DB query optimization | $5-15 | High | Low |
| CDN cache tuning | $2-5 | Low | Low |
| **Total Medium-Term** | **$27-70** | | |

---

### Long-Term Optimizations (Post Phase 5)

| Strategy | Monthly Savings | Effort | Impact |
|----------|-----------------|--------|--------|
| Fine-tuned models (fewer tokens) | $15-30 | High | Medium |
| Self-hosted Qdrant (vs Cosmos vector) | $5-10 | High | Low |
| Remove Application Gateway | $20-40 | High | High (security trade-off) |
| Provisioned Cosmos (if high traffic) | $10-30 | Medium | Medium |
| **Total Long-Term** | **$50-110** | | |

---

### Optimization Decision Tree

```
START: Is monthly cost > $360?
  │
  ├── YES → Check AI costs first (usually largest)
  │         │
  │         ├── AI > $60/month? → Implement response caching
  │         │                   → Review retry rate (reduce regenerations)
  │         │                   → Consider GPT-4o-mini for more tasks
  │         │
  │         └── AI < $60/month? → Check Container costs
  │                              → Right-size instances
  │                              → Enable night shutdown
  │
  └── NO → Is cost > $300?
           │
           ├── YES → Apply quick wins (log retention, sampling)
           │
           └── NO → Cost optimized, monitor for changes
```

---

## Monitoring & Alerts

### Budget Alerts (Required)

Configure these alerts in Azure Cost Management:

| Alert | Threshold | Amount | Action |
|-------|-----------|--------|--------|
| **Warning** | 70% | $252 | Email notification |
| **High** | 83% | $299 | Email + Slack/Teams |
| **Critical** | 93% | $335 | Email + Slack + PagerDuty |
| **Exceeded** | 100% | $360 | All channels + consider scale-down |

**Setup (Azure Portal):**
1. Navigate to Cost Management + Billing
2. Select subscription → Budgets
3. Create budget: $360/month
4. Add alert conditions at 70%, 83%, 93%, 100%
5. Configure action groups for notifications

---

### Cost Monitoring Dashboard

**Key Metrics to Track (Grafana/Azure Monitor):**

| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| Daily cost | <$12 | >$15 |
| AI token usage | <50K/day | >100K/day |
| Container CPU (avg) | 40-60% | >80% or <20% |
| Cosmos RU/s (avg) | <100 | >200 |
| Log ingestion | <500 MB/day | >1 GB/day |

**Grafana Dashboard Panels:**
1. Daily cost trend (7-day rolling)
2. Cost by service (pie chart)
3. AI token usage (line chart)
4. Container utilization (heat map)
5. Projected monthly cost (gauge)

---

### Anomaly Detection

Configure alerts for unusual spending patterns:

| Condition | Alert |
|-----------|-------|
| Daily cost > 150% of 7-day average | Email warning |
| AI tokens > 200% of daily average | Investigate immediately |
| Cosmos RU spike > 500 RU/s sustained | Check for runaway queries |
| Log ingestion spike > 2 GB/day | Check for logging loop |

---

## Cost Projection Calculator

### Simple Calculator

Use this formula to estimate monthly costs:

```
Monthly Cost = Base + (Conversations × Per-Conversation Cost) + Variable

Where:
  Base = $150 (fixed infrastructure)
  Per-Conversation Cost = $0.05-0.10 (AI + compute + data)
  Variable = $20-50 (monitoring, networking, spikes)

Example:
  1000 conversations/day × 30 days = 30,000 conversations/month
  Cost = $150 + (30,000 × $0.07) + $35
  Cost = $150 + $2,100 + $35 = $2,285 ❌ (exceeds budget)

  500 conversations/day × 30 days = 15,000 conversations/month
  Cost = $150 + (15,000 × $0.07) + $35
  Cost = $150 + $1,050 + $35 = $1,235 ❌ (still exceeds)

With optimization (caching, sampling):
  Per-Conversation Cost = $0.03
  Cost = $150 + (15,000 × $0.03) + $35
  Cost = $150 + $450 + $35 = $635 ❌

Realistic Phase 5 (with heavy optimization):
  Per-Conversation Cost = $0.01 (cached, sampled, optimized)
  Cost = $150 + (15,000 × $0.01) + $35
  Cost = $150 + $150 + $35 = $335 ✓
```

**Key Insight:** At $360/month budget, maximum ~20,000 conversations/month with heavy optimization, or ~3,000 conversations/month without optimization.

---

### Detailed Cost Calculator (Spreadsheet)

For detailed planning, use this structure:

| Line Item | Unit | Quantity | Unit Cost | Monthly Total |
|-----------|------|----------|-----------|---------------|
| Container Instances | vCPU-hour | 4,320 | $0.045 | $194 |
| Cosmos DB RUs | Million RUs | 50 | $0.25 | $12.50 |
| Azure OpenAI (GPT-4o) | Million tokens | 10 | $2.50 | $25 |
| Azure OpenAI (GPT-4o-mini) | Million tokens | 5 | $0.15 | $0.75 |
| Blob Storage | GB | 10 | $0.02 | $0.20 |
| Log Analytics | GB ingested | 10 | $2.30 | $23 |
| Application Gateway | Hour | 720 | $0.025 | $18 |
| Key Vault operations | 10K operations | 50 | $0.03 | $1.50 |
| **SUBTOTAL** | | | | **$275** |
| Buffer (15%) | | | | $41 |
| **TOTAL** | | | | **$316** |

---

## Risk Factors & Contingencies

### Cost Risk Matrix

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **AI token spike** (retry loops, verbose responses) | Medium | High (+$50-100) | Cache responses, monitor retry rate |
| **Cosmos DB throttling** (query spike) | Low | Medium (+$20-50) | Optimize queries, add caching |
| **Container scaling runaway** | Low | Medium (+$30-60) | Set max instances, review auto-scale rules |
| **Log ingestion explosion** | Medium | Medium (+$20-40) | Sampling, retention limits, alert on spike |
| **Zendesk upgrade required** | Medium | Low (+$19-49) | Budget headroom, use sandbox |
| **Azure OpenAI rate limit** | Low | High (downtime) | Request quota increase, fallback provider |

---

### Contingency Budget Allocation

Reserve 15% of budget for unexpected costs:

| Category | Budget | Contingency (15%) | Total Ceiling |
|----------|--------|-------------------|---------------|
| Target | $310 | $47 | $357 |
| High estimate | $360 | $54 | $414 |

**Contingency Triggers:**
- Use contingency if any category exceeds estimate by >20%
- Review and reallocate monthly
- Document all contingency usage

---

### Fallback Options

If costs exceed budget despite optimization:

| Scenario | Action | Savings |
|----------|--------|---------|
| **Minor overage (+$20-50)** | Reduce log retention to 3 days, increase sampling to 25% | $15-25 |
| **Moderate overage (+$50-100)** | Switch GPT-4o → GPT-4o-mini for responses, reduce container sizes | $30-50 |
| **Significant overage (+$100+)** | Disable Critic/Supervisor, reduce to 4 agents, remove App Gateway | $50-80 |
| **Emergency** | Scale down to minimum configuration, notify stakeholders | Variable |

---

## Post Phase 5 Optimization Roadmap

### Target: $200-250/month

| Phase | Timeline | Actions | Expected Savings |
|-------|----------|---------|------------------|
| **Immediate** | Week 1-2 | Quick wins (retention, sampling, shutdown) | $40-70 |
| **Short-term** | Month 1-2 | Response caching, right-sizing | $30-50 |
| **Medium-term** | Month 3-6 | Fine-tuned models, Cosmos optimization | $30-50 |
| **Long-term** | Month 6-12 | Self-hosted components, architecture review | $20-40 |
| **TOTAL** | | | **$120-210** |

### Optimized Architecture (Post Phase 5)

```
Current Phase 5: $310-360/month
┌──────────────────────────────────────┐
│ 6 Agents (full size)                 │
│ Cosmos DB Serverless                 │
│ Application Gateway                  │
│ Full tracing (50% sample)            │
│ Azure Content Safety API             │
│ 7-day log retention                  │
└──────────────────────────────────────┘

Optimized: $200-250/month
┌──────────────────────────────────────┐
│ 5 Agents (right-sized) - merge       │
│   Critic into Response               │
│ Cosmos DB Provisioned (if high vol)  │
│ Direct TLS (no App Gateway)          │
│ 10% trace sampling                   │
│ GPT-4o-mini validation (no API)      │
│ 3-day log retention + cold archive   │
└──────────────────────────────────────┘
```

---

## Summary Checklist

### Pre-Deployment Checklist

**Accounts & Subscriptions:**
- [ ] Azure subscription created with Pay-As-You-Go billing
- [ ] Budget set to $360 with alerts at 70%, 83%, 93%, 100%
- [ ] Azure DevOps organization created
- [ ] Service Principal created for Terraform
- [ ] Shopify Partner account with Development Store
- [ ] Zendesk Sandbox/Trial account
- [ ] Mailchimp free account
- [ ] Google Analytics 4 property
- [ ] All API credentials stored in Azure Key Vault

**Cost Optimization:**
- [ ] Log retention set to 7 days
- [ ] Trace sampling configured (50% success, 100% errors)
- [ ] Container auto-scale rules configured (min 1, max 3)
- [ ] Night shutdown scheduled (2am-6am ET)
- [ ] Cost allocation tags applied to all resources
- [ ] Grafana cost dashboard configured

**Monitoring:**
- [ ] Budget alerts tested
- [ ] Cost anomaly detection enabled
- [ ] Daily cost report scheduled
- [ ] Slack/Teams notifications configured

---

## References

- [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/)
- [Azure OpenAI Pricing](https://azure.microsoft.com/pricing/details/cognitive-services/openai-service/)
- [Cosmos DB Pricing](https://azure.microsoft.com/pricing/details/cosmos-db/)
- [Container Instances Pricing](https://azure.microsoft.com/pricing/details/container-instances/)
- [Azure Cost Management Documentation](https://learn.microsoft.com/azure/cost-management-billing/)
- [PROJECT-README.txt](../PROJECT-README.txt) - Original budget constraints
- [CLAUDE.md](../CLAUDE.md) - Project cost optimization principles
- [Architecture Requirements](./architecture-requirements-phase2-5.md) - Detailed service specifications

---

**Document Status:** ✅ Complete (Extended with licensing and growth projections)
**Last Updated:** 2026-01-26
**Maintained By:** Project Team
**Next Review:** After Phase 5 deployment

---

## Pricing Sources

All pricing information sourced from official documentation (January 2026). Verify before deployment:

- [Azure OpenAI Pricing](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/openai-service/)
- [Azure Container Instances Pricing](https://azure.microsoft.com/en-us/pricing/details/container-instances/)
- [Azure Cosmos DB Pricing](https://azure.microsoft.com/en-us/pricing/details/cosmos-db/)
- [Azure Monitor Pricing](https://azure.microsoft.com/en-us/pricing/details/monitor/)
- [Shopify Partner Program](https://www.shopify.com/partners)
- [Zendesk Pricing](https://www.zendesk.com/pricing/)
- [Mailchimp Pricing](https://mailchimp.com/pricing/)
- [Google Analytics Data API Quotas](https://developers.google.com/analytics/devguides/reporting/data/v1/quotas)
- [Docker Pricing](https://www.docker.com/pricing/)
- [HashiCorp Terraform License FAQ](https://www.hashicorp.com/en/license-faq)

---

*This document is designed for technical operators responsible for cost management. For architecture details, see [WIKI-Architecture](./WIKI-Architecture.md).*
