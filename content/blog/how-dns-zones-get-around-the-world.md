---
title: 'How DNS Zones Get Around the World'
date: '2026-12-15T14:35:47-05:00'
status: publish
permalink: /how-dns-zones-get-around-the-world
author: Pete
headerImage: /assets/dns-talk/header.jpeg
headerImageAlt: 'How DNS Zones Get Around the World by Peter Tasker, with a globe showing three connected DNS sites.'
thumbnail: /assets/dns-talk/social.png
thumbnailAlt: 'How DNS Zones Get Around the World by Peter Tasker, with a globe showing three connected DNS sites.'
excerpt: 'My talk on how Lightning Stream gets a DNS change around the world and the 15 months it took to get Azure Blob Storage support upstream.'
type: post
category:
    - Code
tag:
    - DNS
    - Open Source
---

Say you change the IP address for a domain. You query one of your authoritative DNS servers and get the new address. You query another one and get the old address.

It's a caching issue, right?

Well, in this case you've gone straight to the source. The catch is you've got more than one source, and they don't all have the same data yet.

That's the starting point for my talk, [How DNS Zones Get Around the World](https://ptasker.github.io/dns-lightningstream-talk/#/1/0). I just did a very similar talk at GitHub recently, and thought I'd share the slides here.

## Following one DNS change

In the slides I follow a single A record from a PowerDNS server to three sites around the world. Each site answers DNS queries from its own local database (LMDB). So how do we get the change out to all three?

[Lightning Stream](https://github.com/PowerDNS/lightningstream) takes a snapshot of the database and uploads it to object storage. In this example I'm using Azure Blob Storage. Each site downloads the snapshot and applies the changes to its local copy.

Step through the diagram and watch what happens after the first site applies the update. For a little while, all three sites are happily answering queries and two of them are giving you the old IP address.

[![Site A has applied snapshot v2 from Azure Blob Storage while sites B and C still serve v1.](/assets/dns-talk/replication.png)](https://ptasker.github.io/dns-lightningstream-talk/#/7/4)

The fun part is you can break things in the slides. Try taking object storage offline and making another change. The DNS servers can still answer queries. What they can't do is pick up that change until they can get at the new snapshot.

[![With storage offline, the writer has v2 but all three sites still have v1. Site A returns NXDOMAIN for the new name.](/assets/dns-talk/storage-offline.png)](https://ptasker.github.io/dns-lightningstream-talk/#/8/1)

## About that Azure Blob Storage bit...

Adding Azure blob support took some time, but I eventually got it added to SimpleBlob and Lightning Stream.

The storage backend landed in [simpleblob](https://github.com/PowerDNS/simpleblob/pull/114), the library Lightning Stream uses to talk to object storage. I'd also bundled some metrics and Generation ID work into [my Lightning Stream pull request](https://github.com/PowerDNS/lightningstream/pull/96). After some feedback I ended up closing that one and opening [a much smaller PR](https://github.com/PowerDNS/lightningstream/pull/121) that just wired up the storage backend.

That last PR merged on June 4, 2026, the same day [Lightning Stream v1.0.0](https://github.com/PowerDNS/lightningstream/releases/tag/v1.0.0) came out.

My takeaway? What made sense to me as one change wasn't necessarily one decision for the folks who'd be maintaining it. They could say yes to Azure support without having to decide what to do about metrics at the same time. It was great contributing back to open source, and getting our changes merged into the open source project meant that we no longer had to maintain a fork! Win-win.

You can [play around with the slides](https://ptasker.github.io/dns-lightningstream-talk/#/1/0) or [check out the source on GitHub](https://github.com/ptasker/dns-lightningstream-talk).
