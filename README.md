# NOC Decision-Based Monitoring Process

A Graphviz flowchart documenting the NOC monitoring setup, SLA documentation, maintenance, periodic reviews, and client communication workflow.

![NOC Decision-Based Monitoring Process](monitoring-process.svg)

## Files

- `monitoring-process.dot` — editable Graphviz source.
- `monitoring-process.svg` — rendered, scalable flowchart.

## Regenerate the diagram

Install [Graphviz](https://graphviz.org/download/) and run:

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

The flowchart wording follows the supplied DOT source. The malformed `fillcolor` attribute in the `rev_no` node was corrected to `fillcolor=lightcoral`, and the missing statement terminator was added. The stated 95% success figure is reproduced from the supplied source and has not been independently validated.
