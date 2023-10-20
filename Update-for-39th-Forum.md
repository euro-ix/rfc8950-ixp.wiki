# The RFC8950 working group

- RFC8950 = IPv4 BGP route with IPv6 next-hop
- Formerly known as RFC5549 (many implementors refer to this)
- Allows for IPv6-only peering LANs
- Working group
  - led by Aleksi and André
  - founded at 38th forum
  - monthly Zoom meetings (3 so far)
  - Mailing list + Mattermost + GitHub

## What and how?

- Setup a ContainerLabs environment for testing
- Aim to test different vendors' BGP implementations and interoperability
- Document caveats 
- Give recommendations
- Tested/working so far:
  - Arista EOS
  - Juniper JunOS
  - Bird 2.x as Route server
  - (ARouteServer)
- We need more help! Come find us.

## Things we found & working on

- Forwarding requires special configuration
- No IXP peering LAN IP visible in traceroute
- Can RFC8950 peers and traditional peers be safely mixed on the same route server?
- IXP Manager needs improvement for IPv6-only