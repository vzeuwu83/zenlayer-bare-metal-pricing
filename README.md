# Zenlayer Dedicated Server Pricing: What Bare Metal Costs Per Month, Whether Bandwidth Is Included, and Which Discounts Are Still Running (Full Plan Table)

Zenlayer's public price page lists bare metal from **$139.20/mo** for a 4-core, 16 GB machine ($232 list, 40% off) and from **$103.20/mo** for a 4-core, 32 GB box ($172 list, also 40% off). The Elastic Compute line starts at **$8.72/mo** for 1 vCPU and 1 GB RAM. Bandwidth sits outside all of those numbers: on bare metal it is billed separately on top of the monthly rate, and the regional difference in traffic pricing often outweighs the discount on the server itself.

What follows is what the public price page shows, what the larger configurations cost, how traffic changes the total, and which promotions are actually still running in December. Cities and in-stock specs change; the console is the only place that shows your account's real price.

> **Quick answer if you want to decide now:** for one dedicated machine, the 4-core/32 GB at $103.20/mo is the cheapest entry into Zenlayer bare metal, and you size a traffic package on top of it. If you only need a small always-on VM, Elastic Compute at $8.72/mo costs less than any bare metal plan and there is no monthly commitment.
>
> 👉 [Open the bare metal order page to see live specs and prices for your city](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U)

## Every plan on Zenlayer's public price page, plus the larger boxes

The public page shows three plans and says more configurations live in the console. The first three rows below are the official page. The last four come from Zenlayer's partner offer page, where prices already include a 10% channel rate, so treat them as an indication of what bigger machines cost rather than as a universal price.

| Plan | Specs | List price | Discounted price | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| Elastic Compute | 1 vCPU, 1 GB RAM, 20 GB NVMe, 1 IPv4 | $15.50/mo | from $8.72/mo ($0.0121/h) | Per second, pay-as-you-go | [Create a VM](https://console.zenlayer.com/zec/virtualMachine/create?referralCode=yCQu4S3U) |
| Bare metal | 4 cores, 16 GB RAM, 1×2 TB SATA HDD | $232/mo | from $139.20/mo | Monthly subscription | [Order this box](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U) |
| Bare metal | 4 cores, 32 GB RAM, 1×2 TB SATA HDD | $172/mo | from $103.20/mo | Monthly subscription | [Order this box](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U) |
| Bare metal (channel rate) | 10 cores, 64 GB RAM, 2×960 GB SSD | $662/mo | from $595.80/mo | Monthly subscription | [Check availability](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U) |
| Bare metal (channel rate) | 16 cores, 64 GB RAM, 4×480 GB SSD | $682/mo | from $613.80/mo | Monthly subscription | [Check availability](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U) |
| Bare metal (channel rate) | 20 cores, 192 GB RAM, 2×960 GB SSD | $892/mo | from $802.80/mo | Monthly subscription | [Check availability](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U) |
| Bare metal (channel rate) | 32 cores, 768 GB RAM, 4×960 GB SSD | $1,132/mo | from $1,018.80/mo | Monthly subscription | [Check availability](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U) |

Every bare metal row includes one dedicated IPv4 and excludes bandwidth. The Elastic Compute row includes one IPv4 as well, with public traffic metered per GB. Images on the bare metal side cover Windows Server, CentOS, Debian, Ubuntu, Rocky and AlmaLinux; other stock runs Windows as bring-your-own-license.

That is seven plans, not the full catalogue. Zenlayer describes the S-series promotion as covering 75 configurations across three regions and 28 cities, and bare metal stock differs by city, so a given location lists only what it actually has. If you need a specific processor or disk layout, check the console rather than the marketing page.

## The 32 GB plan lists for less than the 16 GB plan

On the public page, the 4-core/32 GB machine has a $172 list price and the 4-core/16 GB machine has $232. The page displays it that way. Regional promotions, generation of hardware and local stock all feed into those badges, and the percentages on the page reflect current regional deals rather than a fixed catalogue. Confirm the number in the console for the city you want before you build a budget around it.

## S, M and L series: what the series names mean for pricing

Zenlayer groups dedicated servers into three series, and the hourly figures quoted for them come from the product pages rather than from the plan table above:

- **S-series**: Intel Xeon E, 4–8 cores, 16–32 GB RAM. $0.587/hour, or from $77/mo in select locations under promotional pricing.
- **M-series**: 16 cores, 64–384 GB RAM. $1.803/hour, or from $519/mo.
- **L-series**: 12–32 cores, 128–384 GB RAM. $2.289/hour, or from $659/mo.

Those are series starting points. They do not line up one-to-one with the $103.20 or $139.20 figures, which are specific configurations with a specific regional discount applied. Use the series numbers to understand the shape of the ladder, and the console quote to understand what you will actually pay.

## Bandwidth is the line item that decides the bill

Zenlayer's price page does not publish bare metal traffic rates at all. It states that public data transfer is billed separately, and that on bare metal you add a committed rate or pay per use. Elastic Compute meters per GB. That is the entire official guidance, which is why two people with identical servers can end up with very different invoices.

The regional spread is large. In Zenlayer's own November promotion copy, standard overage was quoted at **$7/TB in the US and Europe** and **$16.80/TB in Asia**. The same post gave a concrete comparison: a 32 GB all-flash box with a 10 TB package came to **$143.20/mo in Los Angeles** and **$229.20/mo in Singapore**. Identical machine, and the whole gap is traffic.

During the Black Friday window those rates dropped to $4.20/TB in the US and Frankfurt, $10.08/TB in Asia Pacific and $20.16/TB in Dubai, with overage at $0.0042, $0.0102 and $0.0204 per GB respectively. That promotion has ended, so current rates need to be read off the order page. The structure still tells you what to expect: US and Frankfurt traffic is the cheapest per terabyte, Asia Pacific sits roughly two and a half times higher, and Dubai is the most expensive of the three.

Two practical consequences. A budget that fits a Miami box may not survive a move to Singapore at the same traffic volume. And if you cannot predict volume, the flat-rate unmetered bandwidth option on the order page removes the variable entirely, at a fixed monthly cost.

## How billing and release actually work, and where the sources disagree

Elastic Compute is the simple case. It is pay-as-you-go, billed by the second, and the monthly figure is an estimate at 720 hours of continuous use. Delete the instance and billing stops, with no cancellation fee.

Bare metal is where you need to read carefully. The price page describes it as a monthly subscription, prepaid by the month: "its monthly price is what you pay," and billing follows the monthly term rather than stopping when you release the machine. The hourly number on the same page is explicitly labelled as the 720-hour equivalent of the monthly price, not a separate hourly product.

Zenlayer's own Black Friday post described it differently, saying bare metal is priced by the hour and metered by the minute, so running a three-day benchmark and handing the machine back would not cost a full month. A third-party listing repeats that framing, describing hourly pay-as-you-go or discounted monthly commitments. Three descriptions, one product.

The safe approach is to assume monthly prepayment until the order page for your specific model tells you otherwise. Zenlayer's console documentation adds two rules that hold either way: services ordered on zenConsole are non-refundable, and unsubscribing a subscription deactivates it at the end of the billing cycle (usually 30 days), with the resource retrievable for 24 hours before permanent deletion.

👉 [Check the billing terms shown on the order page before you commit](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U)

## Which discounts are still live in December

Most of the Black Friday activity is over. The 50% off selected dedicated servers and 40% off traffic ran until **December 1 at 23:59:59**, and anything ordered inside that window renews at the same price for as long as you keep it. That renewal clause mattered more than the headline discount, but it only applies to orders placed during the window. The top-up bonus ($100 in, a $50 voucher, with a $25 credit for a new account's first order) closed on December 2–3 depending on which post you read.

Still running: **S-series bare metal at 40% off through December 31**, covering three regions, 28 cities and 75 configurations. That is the only promotion with a stated end date that has not yet passed.

Stacking rules matter here. The S-series 40% does not combine with Zenlayer's term discounts, which are 30% for a three-month commitment and 35% for twelve months on other models. If you are looking at an S-series machine, the 40% is the deal; if you are looking at an M or L machine, the multi-month discount is what applies.

There is also a channel arrangement on Zenlayer's partner page: accounts signing up through that partner get 10% off every order, and the better of the channel rate or the platform promotion applies. Those prices are tied to that signup path, so do not assume they carry over to a different referral link.

👉 [See which S-series configurations are still discounted in your city](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U)

## Picking by workload

**A small service, cron jobs, a lightweight API or a jump box.** Elastic Compute at $8.72/mo. Nothing on the bare metal side competes on price, and per-second billing means you can throw it away when the project ends.

**One dedicated box in the US with moderate traffic.** The 4-core/32 GB at $103.20/mo plus a traffic package. For scale reference only, Black Friday pricing (ended December 1) put a 32 GB Miami machine with 3 TB at $98.60/mo, which tells you the server-plus-traffic bundle lands near $100–150 depending on volume.

**Asia Pacific.** Ho Chi Minh City, Singapore, Jakarta, Manila, Hong Kong, Mumbai and Kuala Lumpur are all self-serve bare metal locations. The expired Black Friday table ranked HCMC cheapest in the region at $121.24/mo against Singapore at $146.24 and Jakarta and Manila at $151.24, so expect a similar ordering even at list prices. Traffic at $16.80/TB is the part that hurts.

**Europe.** Frankfurt is the self-serve bare metal location and shares the cheaper US-level traffic rate, which makes it the least expensive European option for outbound-heavy workloads.

**Large memory.** The 20-core/192 GB and 32-core/768 GB boxes only make sense if you are consolidating many smaller machines or running in-memory workloads. Below that, the 10-core/64 GB at $595.80/mo is the first real step up.

**Not covered by any of this:** GPU instances for AI inference are a separate product line with separate pricing, and colocation, CDN and private backbone are sold outside the self-serve plan table.

## Before you order

Two things determine whether the number you saw here is the number you pay.

First, whether the regional discount is still applied. The percentages on the price page reflect current regional promotions, and the S-series 40% has a December 31 end date. The console quote is the authoritative one.

Second, the billing mode and the bandwidth mode on the specific model. Bare metal may be quoted monthly or hourly depending on the page you read, and traffic may be a package, a committed rate or flat-rate unmetered. Both are selectable at order time, and both change the effective monthly cost more than the server discount does.

👉 [Start from the console to get your account's live bare metal pricing](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)
