# Ernie’s Packaging Co.

[The Lab](https://github.com/jamesburchill/programmable-business-lab) · [Bert’s Coffee](https://github.com/jamesburchill/pbl-berts-coffee) · [Ernie’s Packaging](https://github.com/jamesburchill/pbl-ernies-packaging) · [Oscar’s Packaging](https://github.com/jamesburchill/pbl-oscars-packaging)

**How soon should Ernie tell Bert the truck might be late?**

Ernie sells packaging. This repository is for the supplier’s quoting rules, stock reservations and delivery commitments. Ernie’s test starts with a promise and follows it all the way to the buyer’s loading dock.

This fictional business is part of James Burchill’s [Programmable Business Lab](https://theprogrammablebusiness.com/#lab). Ernie starts as both owner and manager. The company keeps its orders and obligations if the owner, manager, AI model or host changes.

## Business definition

[Business settings and rules](business.json) and [website copy and branding](website.json) are the version 1 inputs for this fictional business. These files are inert JSON. The private lab supplies the runtime and validates both files. They contain no live account data or credentials.

Prices, cash and spending limits use integer CAD cents. Quantities count individual bags. Days use the simulation clock, starting at zero. The mandate expires at the start of its specified day. The owner and manager are separate appointments even when their identifiers match.

The supplier quotes its configured unit price and delivery day. It checks compatible stock, minimum quantity, the mandate limit in units, maximum discount from list and minimum gross margin as a percentage of sales. Offers expire at the start of the specified validity day. Individual experiments may vary quoted prices and dates.

## Work through the promise

In the reference case, [Bert](https://github.com/jamesburchill/pbl-berts-coffee) orders 10,000 bags at $0.20 each. Ernie promises delivery on day three. The order is worth $2,000 in simulated Canadian dollars.

Run the same order twice. In one version, the truck leaves on time. In the other, collection slips and delivery moves to day six. Bert has five days of stock. By the time Bert reports the shortage, the best chance to help him may have passed.

## A rule worth testing

> If the carrier hasn’t confirmed collection by the last time we can arrange a replacement, tell Bert what’s at risk and ask dispatch for an alternative.

What evidence should Ernie need before sending that warning? A missing scan might mean the truck never arrived. It might also mean the driver forgot to scan the pallet.

Compare warning time, false alarms, recovery costs and actual delivery. Check that any replacement shipment is authorized and the original order is fulfilled only once. In a separate competition test, [Oscar](https://github.com/jamesburchill/pbl-oscars-packaging) offers a cheaper alternative.

## Suggest a delivery test

Describe the first sign of trouble you would trust. How much time would Bert have left to act? What evidence would convince you it was a false alarm?

[Open an issue here](https://github.com/jamesburchill/pbl-ernies-packaging/issues/new) with your proposed rule, your prediction and the evidence that would change your mind. Plain English is welcome. For a scenario involving several companies, [suggest a lab experiment](https://github.com/jamesburchill/programmable-business-lab/issues/new).

Use invented figures. Leave out customer names, private contracts, credentials and proprietary information. Issues are public. I may select ideas for a trial or a field note, with no guaranteed review, test or publication date.

[The Programmable Business](https://theprogrammablebusiness.com/#lab) · [Field Notes 001: Building a Synthetic Economy](https://vault.jamesburchill.com/content/2026/12/programmable-business-lab-field-notes-001-building-a-synthetic-economy/) · [James Burchill](https://jamesburchill.com/)
