# 8. Market efficiency of the simulation

| Form | Prices include | Cannot be beaten using |
|---|---|---|
| Weak | Past prices | Charts and trends |
| Semi-strong | All public information | News and research |
| Strong | All information, including private | Even insider information |

**Design:** the simulation looks like a semi-strong market. Prices react to public headlines, and every team had the same headlines and research pack, so it is not strong-form.

**Behaviour:** it acted closer to weak-form efficient.

- Prices often kept moving after a headline. For example, Nvidia rose from +53.8% to +58.7%, and Shell kept rising after its net zero and EV charging news.
- The research pack flagged events before they happened (Shell's transition plan, carbon capture, Sizewell C, VW earnings).
- Using public information only, we were ≈ 3.6 points ahead of the benchmark at halftime (estimate). In a truly semi-strong market that should not be possible.

This is a judgement from one run of the simulation, not a statistical test.
