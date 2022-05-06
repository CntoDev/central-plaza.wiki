To comply with our hosting bandwidth limitations of 100mbps a limit is enforced on the Firewall.

Since we want to avoid non essential services (i.e. everything but Arma 3 Server and TeamSpeak 3 Server) to consume bandwidth during community events, further limiting to traffic is enforced on `Essentials Server` in order to prioritize TeamSpeak 3 Server above downloading mods through our repository hosting as they reside on the same machine. The prioritization is applied by the means of traffic control through `tc`, see details below.

Instead of imposing arbitrary bandwidth limits to HTTP/S traffic that is used by repository downloading, a priority policy is in place that considers traffic for ports `22` and `9987` (SSH and TS3 respectively) as _high priority_ and traffic for ports `80` and `443` as _low priority_. The most common setup of a `prio qdisc` is used, a short sum-up is reported below.

To implement the policy, a `qdisc` with the `prio` scheduler (handle `1:`) is attached to the `root` node of the `enp1s0` interface. Attached to the `qdisc` are three `classes` (with classids `1:1`, `1:2` and `1:3`) representing segmenting of traffic based on priority, with lower numbers comes higher priority. Each `class` then contains its own `qdisc`. Since no further traffic shaping is needed, all three `classes` contain a `sfq qdisc`. Refer to the commands below for the current setup.

```bash
# Create the main qdisc with priority scheduling policy.
# Three classes are automatically created: 1:1, 1:2, 1:3
tc qdisc add dev enp1s0 parent root handle 1:0 prio

# Attach a qdisc with sfq policy to each class
tc qdisc add dev enp1s0 parent 1:1 handle 10: sfq
tc qdisc add dev enp1s0 parent 1:2 handle 20: sfq
tc qdisc add dev enp1s0 parent 1:3 handle 30: sfq

# Send SSH traffic (port 22) to highest-priority class (1:1)
tc filter add dev enp1s0 parent 1: protocol ip prio 1 u32 match ip dport 22 0xffff flowid 1:1
tc filter add dev enp1s0 parent 1: protocol ip prio 1 u32 match ip sport 22 0xffff flowid 1:1

# Send TS3 voice traffic (port 9987) to highest-priority class (1:1)
tc filter add dev enp1s0 parent 1: protocol ip prio 1 u32 match ip sport 9987 0xffff flowid 1:1

# Send HTTP/S traffic (ports 80, 443) to lowest-priority class (1:3)
tc filter add dev enp1s0 parent 1: protocol ip prio 1 u32 match ip sport 80 0xffff flowid 1:3
tc filter add dev enp1s0 parent 1: protocol ip prio 1 u32 match ip sport 443 0xffff flowid 1:3
```

There are currently no `filters` in place to send traffic to `class 1:2`.