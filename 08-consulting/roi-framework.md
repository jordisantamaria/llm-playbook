# ROI Framework

## How to Justify the Investment

The client doesn't buy "AI" — they buy **time savings, error reduction, or new capability**. Your job is to quantify it.

## ROI Formula

```
ROI = (Monthly benefit - Monthly cost) / Monthly cost × 100%

Benefit = Time savings + Error reduction + New revenue
Cost = Your development rate + API costs + Infrastructure + Maintenance
```

## Types of Benefits

### 1. Time Savings (the easiest to quantify)

```
People affected × Hours saved/week × Cost/hour × 4 weeks

Example: Internal knowledge base
- 100 employees use the system
- Each saves 30 min/week searching for information
- Average cost per hour: ¥3,000
- Savings: 100 × 0.5h × ¥3,000 × 4 = ¥600,000/month
```

### 2. Error Reduction

```
Errors/month × Cost per error

Example: Invoice extraction
- 500 invoices/month processed manually
- Error rate: 5% = 25 errors/month
- Cost per error (correction + impact): ¥10,000
- Savings: 25 × ¥10,000 = ¥250,000/month
```

### 3. New Capability

Harder to quantify but often the most valuable:
- "Now they can serve customers 24/7" (before only 9-18)
- "Now they can process 10x more documents without hiring"
- "Now new employees are productive in 1 week instead of 1 month"

## Full Example: Support Chatbot

### Costs

| Item | Monthly |
|---------|---------|
| Your rate (maintenance, 10h/month) | ¥500,000 |
| API (Claude Sonnet) | ¥17,000 |
| Infrastructure | ¥7,000 |
| **Total cost** | **¥524,000/month** |

### Benefits

| Item | Monthly |
|---------|---------|
| 60% fewer tickets to human agents (3 agents × 60% × ¥300,000) | ¥540,000 |
| 24/7 availability (captures 10% more queries outside business hours) | ¥150,000 |
| Reduced response time (improves satisfaction → retention) | Hard to quantify |
| **Total benefit** | **≥ ¥690,000/month** |

### ROI

```
ROI = (¥690,000 - ¥524,000) / ¥524,000 × 100% = 31.7%
Payback: Immediate (benefit > cost from month 1)
```

## How to Present It

Don't use a boring spreadsheet. In the proposal:

1. **The problem** — "Your team spends X hours/month on Y task"
2. **The current cost** — "This is equivalent to ¥Z/month"
3. **The solution** — "An AI system that automates 60-70% of this task"
4. **The investment** — "Total cost: ¥X/month (development + API + infra)"
5. **The return** — "Estimated savings: ¥Y/month. Positive ROI from month 1"
6. **The mitigated risk** — "We start with a 1-month MVP to validate the numbers"

## Sources

- [McKinsey — The Economic Potential of Generative AI](https://www.mckinsey.com/capabilities/mckinsey-digital/our-insights/the-economic-potential-of-generative-ai-the-next-productivity-frontier)
- [a16z — AI in the Enterprise](https://a16z.com/ai/)
