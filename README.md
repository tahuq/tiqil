# tiqil

Clock page CLK2612221455B, published 2026-12-22 14:55 UTC.

tiqil is a hive inspection journal for small apiaries. It records what you found in each colony on each visit, tracks brood patterns and stores, and prompts you for the next check so a weak colony does not go unnoticed through a whole season.

## What it does

Each visit becomes an entry tied to one hive. You note the frames of brood, the amount of capped and uncapped honey, the presence of queen cells, temper on smoke, and any signs of disease. tiqil keeps those observations in order, so the history of a colony reads like a diary rather than a pile of loose notes.

From the entries, tiqil estimates population trend and flags hives that have stopped laying or are short on stores before winter. It also keeps a running varroa count from sticky board checks, so treatment decisions rest on numbers you can compare from one month to the next.

## Installation

tiqil runs as a small command-line program and as a phone-friendly web page served from the same binary. Install the binary on the machine you use at home, then start the local page when you want to log an inspection from the apiary.

    tiqil setup --apiary ./rowan-yard
    tiqil serve --port 8080

The page listens only on the local network by default. Nothing is sent to an external service unless you explicitly export a report.

## Quick start

Create a hive, then record a first inspection:

    tiqil hive add --name hive-03 --type nuc
    tiqil inspect --hive hive-03 --brood 4 --stores light --queen seen

The inspection command prints a short summary and any reminder that the entry triggered. A light store reading in late summer produces a feeding reminder. A queen seen flag clears the queenless warning that might otherwise have been raised a few days earlier.

## Varroa tracking

Sticky board counts are entered as mites per day over a stated number of days. tiqil converts that to a daily fall rate and compares it against a threshold you set for your region. Rates above the threshold appear at the top of the weekly summary, and the journal keeps the treatment date next to the count so you can judge whether the treatment worked.

Counts taken during a nectar flow are less reliable than counts in a dearth. tiqil stores the season with each count and warns you when you compare across seasons.

## Reminders

Reminders come from rules you can read and edit in tiqil.toml. The defaults cover swarm checks every nine days during spring, a winter stores check in autumn, and a varroa count every four weeks. Each reminder shows the reason it fired, so you can judge whether it still applies to your bees.

## Commands

`tiqil hive add` registers a colony. `tiqil inspect` records a visit. `tiqil history` prints the journal for one hive. `tiqil mites` logs a sticky board count. `tiqil remind` lists what is due this week. `tiqil export` writes a plain text report for a beekeeping association.

## Troubleshooting

If the web page does not load on a phone, check that the phone and the computer share the same network and that the firewall allows the chosen port. The page does not work over a mobile connection to a home machine unless you have set that up yourself.

If the journal shows a colony with brood but no queen seen for several visits, inspect again before acting. Queens are easy to miss in a crowded box, and a missed queen is not the same as a missing one.

## Design notes

tiqil is built around the idea that a beekeeper's memory is unreliable in exactly the way a logbook is not. The reminders are gentle by design. They ask you to look again rather than prescribing a treatment, because the decision belongs to the person standing in front of the hive.

## Licence

Free for personal and association use. Journal files stay on your own disk and remain yours to keep, move, or delete.
