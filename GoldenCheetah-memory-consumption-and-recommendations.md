The ride cache precomputes all Metrics for all activities and for each interval and maintains them in RAM for faster access. Its not unusual to see GC consuming > 1GB of RAM. This isn't much different than other major desktop apps.

This does mean that startup and exit aren't instant since the ride cache must be loaded from disk on startup, and saved to disk on exit. The alternative is computing on demand which makes the overall experience very slow.

At present there are quite a few heavy computations:
1. 367 metrics for every activity and every interval - since v3.0
2. 17 mean maximal curves, 12 distribution curves, 7 time in zone distributions from every activity - since v3.0
3. 6 pd model estimates for cp, w', cp/kg, w'/kg for rolling 6 week window over all history - since v3.2
4. identify and filter maximal performances across all rides - new in v3.5

On top of this memory is consumed and kept:
1. activities you have viewed / edited since starting GC
2. chart curves for every chart for the current ride or date range selected
3. aggregated meanmax curves for every date range defined in Trends view

We would heartily recommend getting a SSD and replacing any old HD, and 8GB ram is pretty much the minimum for anyone these days and will be just fine unless you have > 1000 activities in your history.