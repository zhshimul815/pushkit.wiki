# Per Subscriber Pacing

PushKit caps how often any one subscriber can be notified, per site. Two settings control it: the maximum notifications per subscriber per day (default 3) and a minimum gap between sends.

The caps are enforced inside the audience query itself, so no send path — composer, scheduled campaign, or auto-push — can exceed them. A subscriber who has already hit the daily cap is simply left out of the next audience until the window passes.

Pacing exists to protect engagement: since October 2025 Chrome can automatically revoke notification permission for high-volume sites whose subscribers rarely interact. Keeping volume per person bounded helps a site stay on the right side of that rule.

Project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)