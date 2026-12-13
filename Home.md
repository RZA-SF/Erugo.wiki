# Erugo, RZA-SF Edition

This is RZA-SF's fork of [ErugoOSS/Erugo](https://github.com/ErugoOSS/Erugo), 
a self-hosted file sharing application.

## About this fork

This fork originated from Erugo 0.2.15 and this fork has contributed security fixes and feature enhancements that have since been merged upstream. As of Erugo 0.4.1, this fork tracks upstream closely. However with Eurgo 0.5.0, which was released December 13, 2026, there are no planned updates originating from this fork. Please plan to upgrade your RZA-SF containers to ErugoOSS if you haven't already. See more below.

Some extra good news: Features I'm working on will be contributed to ErugoOSS going forward. :-)

Container builds from this fork (e.g. `erugo-0.2.15-47f27d6`) were distributed 
prior to those improvements reaching upstream. If you are running one of those 
builds, see the upgrade notes below.

> **Important:** Anyone running a RZA-SF/Erugo container build 
> (`erugo-0.2.16-6c61323`, `erugo-0.2.15-47f27d6`, `erugo-0.2.15-bde0a55`, 
> or any earlier version) is strongly encouraged to upgrade to 
> [ErugoOSS/Erugo](https://github.com/ErugoOSS/Erugo) 0.3.3 or later.
> See [upgrade notes](RZA‐SF-version-(Erugo-project-fork)#upgrading) for details.

## Key features contributed by this fork, included in Erugo 0.3.0 onwards

- **Share file management** — add or replace files on existing shares
- **Share expiration extension** — extend the expiry date of an active share
- **Share cloning** — duplicate a share with its files intact
- **Pending deletion** — expired shares enter a pending state before purge, with admin override
- **Admin share deletion** — admins can immediately delete any share with typed confirmation
- **Physical storage tracking** — true disk usage via inode deduplication

## Pages

- [RZA‐SF version — upgrade notes & fork history](RZA‐SF-version-(Erugo-project-fork))

## Upstream

For the canonical Erugo project, documentation, and latest releases, see 
[ErugoOSS/Erugo](https://github.com/ErugoOSS/Erugo).
