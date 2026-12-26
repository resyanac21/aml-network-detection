AML Network Detection
Can transaction-network features improve an AML review queue with a budget of 100 accounts per day? Inspired by a Bank Indonesia working paper, I tested Gradient Boosting, counterparty features and GraphSAGE using synthetic IBM AML data.

Across two test days, Gradient Boosting surfaced 22 labelled account-day cases. Adding unique sender and receiver counts increased this to 27. GraphSAGE also surfaced 27, with higher average precision across the full ranking.