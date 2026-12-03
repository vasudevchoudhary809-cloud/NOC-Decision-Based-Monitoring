# NOC Decision-Based Monitoring Process

A decision-based flowchart covering monitoring setup, SLA documentation, maintenance, periodic reviews, and client communication.

## Process flow

```mermaid
flowchart TB
    START([Start Monitoring Setup<br/>Inventory + SOP by PM, reviewed by Sid])
    INV{"Is inventory updated<br/>and SOP reviewed?"}
    INVYES([Proceed to Monitoring Goes Live])
    INVNO["Disadvantage:<br/>Missing hosts<br/>Wrong config<br/>Rework and delays"]

    LIVE([Monitoring Goes Live<br/>95% Success])
    SLA{"Are SLA updates documented<br/>in tickets P1/P2/P3?"}
    SLAYES([Proceed to Maintenance])
    SLANO["Disadvantage:<br/>SLA breach<br/>No accountability<br/>Client escalation"]

    MAINT([Maintenance])
    TYPE{"Planned or Emergency?"}
    PLAN([Planned Maintenance<br/>RFC + CHG Mgmt<br/>MIS/MEA Board<br/>Google Meet])
    PLANNO["Disadvantage:<br/>False incident alerts<br/>Wrong escalations"]
    EMERG([Emergency Maintenance<br/>P1 Ticket + RCA<br/>Verified by PM<br/>Closure with ETR])
    EMERGNO["Disadvantage:<br/>Financial loss<br/>Breach of contract<br/>Escalations"]

    REVIEW([Quarterly/Monthly Reviews<br/>PM updates inventory<br/>MIS tracker updated])
    PMREVIEW{"Did PM perform reviews?"}
    REVIEWYES([Proceed to Communication & Updates])
    REVIEWNO["Disadvantage:<br/>Outdated system info<br/>Monitoring gaps<br/>Client dissatisfaction"]
    HOW["How to do it:<br/>Quarterly review of Inventory & MIS Tracker sheet<br/>PM joins the morning MIS call<br/>PM intervenes for regular updates; if no response, escalate to CS<br/>If that fails, PM/CS converts it to a Project ticket"]

    COMM([Communication & Updates<br/>WCR1 → WCR2 → WCR3 → PM/CS escalation])
    CLIENT{"Did client respond?"}
    CLOSED([Tickets closed properly])
    CLIENTNO["Disadvantage:<br/>Resolution delayed<br/>Client frustrated<br/>Project ticket escalation"]
    END([End:<br/>Monitoring process documented and shared with client<br/>End-to-end Incident Management])

    START --> INV
    INV -- Yes --> INVYES --> LIVE --> SLA
    INV -- No --> INVNO
    SLA -- Yes --> SLAYES --> MAINT --> TYPE
    SLA -- No --> SLANO
    TYPE -- Planned --> PLAN
    TYPE -- Emergency --> EMERG
    PLAN --> REVIEW
    PLAN -. If not documented .-> PLANNO
    EMERG --> REVIEW
    EMERG -. If not RCA/ETR .-> EMERGNO
    REVIEW --> PMREVIEW
    PMREVIEW -- Yes --> REVIEWYES --> COMM
    PMREVIEW -- No --> REVIEWNO
    PMREVIEW -- How --> HOW
    COMM --> CLIENT
    CLIENT -- Yes --> CLOSED --> END
    CLIENT -- No --> CLIENTNO

    classDef process fill:#d9efff,stroke:#333,color:#111;
    classDef decision fill:#fff4c2,stroke:#333,color:#111;
    classDef disadvantage fill:#f7b6b6,stroke:#333,color:#111;
    classDef guidance fill:#c9f2c7,stroke:#333,color:#111;
    class START,INVYES,LIVE,SLAYES,MAINT,PLAN,EMERG,REVIEW,REVIEWYES,COMM,CLOSED,END process;
    class INV,SLA,TYPE,PMREVIEW,CLIENT decision;
    class INVNO,SLANO,PLANNO,EMERGNO,REVIEWNO,CLIENTNO disadvantage;
    class HOW guidance;
```

## Editable source

- [`monitoring-process.dot`](monitoring-process.dot) — Graphviz source. Regenerate a local SVG with the command below.

```bash
dot -Tsvg monitoring-process.dot -o monitoring-process.svg
dot -Tpng monitoring-process.dot -o monitoring-process.png
```

## Process areas

1. Monitoring setup: inventory and SOP review.
2. Monitoring go-live and SLA documentation in P1/P2/P3 tickets.
3. Planned and emergency maintenance.
4. Quarterly/monthly reviews of inventory and the MIS tracker.
5. Client communication, escalation, and ticket closure.

## Source notes

The DOT source follows the supplied process. The malformed `fillcolor` attribute in the `rev_no` node was corrected to `fillcolor=lightcoral`, and the missing statement terminator was added. The stated 95% success figure is reproduced from the supplied source and has not been independently validated.
