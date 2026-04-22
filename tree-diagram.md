```mermaid
flowchart TD
    START([🌿 START\nWelcome]) --> A1_OPEN

    subgraph AXIS1["🔷 AXIS 1: LOCUS — Victim vs Victor"]
        A1_OPEN[Q: Weather report for today?] --> A1_D1{Decision}
        A1_D1 -->|Sunny / Unpredictable| A1_Q_AGENCY_HIGH[Q: What made things go well?]
        A1_D1 -->|Overcast / Stormy| A1_Q_AGENCY_LOW[Q: First instinct when hard?]

        A1_Q_AGENCY_HIGH --> A1_D2{Decision}
        A1_D2 -->|Prepared / Adapted| A1_Q2_INT[Q: Where did you have more choice?]
        A1_D2 -->|Team / Lucky| A1_Q2_EXT_SOFT[Q: What did *you* do?]

        A1_Q_AGENCY_LOW --> A1_D3{Decision}
        A1_D3 -->|Controlled / Pushed through| A1_Q2_HYBRID[Q: What did you actually control?]
        A1_D3 -->|Waited / Lost momentum| A1_Q2_EXT_HARD[Q: Find one thing you did]

        A1_Q2_INT --> A1_R_INT[💬 Reflection: You stay in the game]
        A1_Q2_EXT_SOFT --> A1_R_EXT_SOFT[💬 Reflection: Small agency counts]
        A1_Q2_HYBRID --> A1_R_INT
        A1_Q2_EXT_HARD --> A1_R_EXT_HARD[💬 Reflection: You were still there]
    end

    A1_R_INT --> BRIDGE_1_2[→ Bridge: From handling to giving]
    A1_R_EXT_SOFT --> BRIDGE_1_2
    A1_R_EXT_HARD --> BRIDGE_1_2

    subgraph AXIS2["🔶 AXIS 2: ORIENTATION — Entitlement vs Contribution"]
        BRIDGE_1_2 --> A2_OPEN[Q: Direction of energy today?]
        A2_OPEN --> A2_D1{Decision}
        A2_D1 -->|Giving| A2_Q2_CONTRIBUTION[Q: What did giving look like?]
        A2_D1 -->|Receiving / Heads-down| A2_Q2_NEUTRAL[Q: Did you notice someone needing help?]
        A2_D1 -->|Tracking score| A2_Q2_ENTITLEMENT[Q: What was underneath the tracking?]

        A2_Q2_CONTRIBUTION --> A2_Q3_CONTRIBUTION[Q: Did you get recognition?]
        A2_Q2_NEUTRAL --> A2_Q3_NEUTRAL[Q: How would others describe your presence?]
        A2_Q2_ENTITLEMENT --> A2_Q3_ENTITLEMENT[Q: Did you give without tracking?]

        A2_Q3_CONTRIBUTION --> A2_R_CONTRIBUTION[💬 Reflection: Giving compounds trust]
        A2_Q3_NEUTRAL --> A2_R_NEUTRAL[💬 Reflection: Sharpen your antenna]
        A2_Q3_ENTITLEMENT --> A2_R_ENTITLEMENT[💬 Reflection: Entitlement vs exhaustion]
    end

    A2_R_CONTRIBUTION --> BRIDGE_2_3[→ Bridge: From giving to widening]
    A2_R_NEUTRAL --> BRIDGE_2_3
    A2_R_ENTITLEMENT --> BRIDGE_2_3

    subgraph AXIS3["🔸 AXIS 3: RADIUS — Self-Centric vs Altrocentric"]
        BRIDGE_2_3 --> A3_OPEN[Q: Whose experience came to mind?]
        A3_OPEN --> A3_D1{Decision}
        A3_D1 -->|Mine| A3_Q2_SELF[Q: How was your struggle landing?]
        A3_D1 -->|My team| A3_Q2_TEAM[Q: Who had it hardest on the team?]
        A3_D1 -->|Colleague / Customer| A3_Q2_OTHER[Q: What did that awareness do?]

        A3_Q2_SELF --> A3_Q3_SELF[Q: Someone who needed you today?]
        A3_Q2_TEAM --> A3_Q3_TEAM[Q: What does your work amount to?]
        A3_Q2_OTHER --> A3_Q3_OTHER[Q: Did it cost or give energy?]

        A3_Q3_SELF --> A3_R_SELF[💬 Reflection: Radius contracts in hard times]
        A3_Q3_TEAM --> A3_R_TEAM[💬 Reflection: Did the team leave better?]
        A3_Q3_OTHER --> A3_R_OTHER[💬 Reflection: Maslow's peak]
    end

    A3_R_SELF --> A3_FINAL_Q
    A3_R_TEAM --> A3_FINAL_Q
    A3_R_OTHER --> A3_FINAL_Q

    A3_FINAL_Q[Q: One thing to do differently tomorrow?] --> SUMMARY
    SUMMARY[📊 Summary: Your path tonight] --> END([🌙 END\nRest well])

    style AXIS1 fill:#e8f0fe,stroke:#4a90d9
    style AXIS2 fill:#fef3e2,stroke:#e8960c
    style AXIS3 fill:#e8f5e9,stroke:#4caf50
    style START fill:#1a1a2e,color:#fff
    style END fill:#1a1a2e,color:#fff
    style SUMMARY fill:#4a4a7a,color:#fff
```
