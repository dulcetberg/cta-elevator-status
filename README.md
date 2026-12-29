# CTA elevator status (live data file)

`status.json` is the data behind https://bergstromgis.com/work/cta-elevators.html. It's rebuilt every
5 minutes from an independent collector that has checked CTA's public Customer Alerts feed since
December 15, 2026, and it replaces itself each time, so this repo only ever has one commit.

- `out`: elevator alerts active at the last check (station `map_id`, entrance if CTA names one, start time, CTA's estimated return).
- `stations`: every accessible 'L' station (City of Chicago data portal, *List of 'L' Stops*), with outage count, hours out and recent outages since December 15, 2026.

Not affiliated with CTA. Analysis by Brian Bergstrom.
