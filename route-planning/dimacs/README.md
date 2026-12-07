# DIMACS Florida road network

The Florida road network of the
[9th DIMACS Implementation Challenge](http://www.dis.uniroma1.it/challenge9/download.shtml) on shortest paths,
derived from the TIGER/Line data of the US Census Bureau:

| File | Content |
|------|---------|
| `USA-road-d.FLA.gr.gz` | 1,070,376 nodes, 2,712,798 arcs, length in tenths of a meter |
| `USA-road-t.FLA.gr.gz` | the same arcs in the same order, travel time |
| `USA-road-d.FLA.co.gz` | the coordinates of the 1,070,376 nodes, in millionths of a degree |

The challenge's website (`www.diag.uniroma1.it`, formerly `www.dis.uniroma1.it`) is no longer reachable, so the
files are kept here, unchanged. They were retrieved from the Internet Archive's snapshots of 2016-12-21 of
`http://www.dis.uniroma1.it/challenge9/data/`. `SHA256SUMS` lists their checksums:

```bash
shasum -a 256 -c SHA256SUMS
```

If you use them in a publication, cite: C. Demetrescu, A. V. Goldberg, D. S. Johnson (eds.),
*The Shortest Path Problem: Ninth DIMACS Implementation Challenge*, 2009.
