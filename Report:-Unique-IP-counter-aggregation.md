Some notes and thoughts on the methods I've been experimenting with to try and come up with an efficient alternative to counting unique IP addresses observed for every metric in the unfiltered traffic feed.

### Aggregation by parent prefix

Approach: instead of maintaining a set of unique IP addresses, we instead maintain a list of unique /N prefixes where N represents the level of detail that we want to retain in our final numbers (likely /29s or /30s -- /24s are probably too coarse for destination IP counting on the telescope).

For example, if the detail level is set to /30 then every observed address will be masked to obtain its parent /30 subnet and that masked address will be inserted into our unique IP set instead.

Pros:
 * all observed addresses are accounted for, even if they are aggregated into a containing prefix
 * values reported over time seems to follow the trend of an equivalent per-address count very closely
 * smaller sets will give us decent gains in terms of memory usage

Cons:
 * can no longer make explicit claims about exact number or proportion of IP addresses that are involved in any given interval for any given metric
 * performance gain in terms of CPU time is not large -- we have to do the same number of set lookups, but will end up making less set insertions. Our sets will also be proportionally smaller, of course, which may help as well
  

### Sampling

Approach: once again, reduce each observed address to its parent /N subnet, where N is again pre-determined as the acceptable level of granular detail for our "address" count. This time, however we only insert an address into the map if it is the Mth address in the subnet and ignore all other addresses.

Pros:
 * much larger performance gains compared with aggregation method, both in terms of CPU and memory usage
 * values reported over time mostly follows the trend of an equivalent per-address count

Cons:
 * some slight discrepancies in value trend over time, so not quite as close an approximation as an aggregated count
 * choice of M may affect the utility of this metric (if M always skips .255 but there is a scan that targets .255 addresses, then we will miss it entirely in our series)
 * resulting value has even less direct relationship to the raw unique IP address count, definitely only useful for relative comparisons

#### Example
(where N=30 and M=1) -- consider subnet `44.100.0.0/30`:

  * if we observe address `44.100.0.0`, it is ignored
  * if we observe address `44.100.0.1`, then we insert it into the set
  * if we observe address `44.100.0.2`, it is ignored
  * if we observe address `44.100.0.3`, it is ignored

So we are effectively "sampling" specific addresses from each /N subnet and ignoring all others, in the hope that will give us a representative view of spread of traffic across the entire address space.


## Other considerations

Remember, that it is really only the `unfiltered` stream that needs this sort of magic -- all of our other streams can happily continue counting all IP addresses as they have much lower packet per second workloads to deal with. 