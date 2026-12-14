# Welcome to RZA-SF's fork of Erugo (see upgrading notes below)

### December 2026

Much has happened since the creation of this fork originally based on _Erugo 0.2.15_; Namely, Erugo's creator Dean Ward has returned and invited folks who've been working on improving Erugo to join him as maintainers of the project.  An exciting development, both that the project continues on as its original repo is revived, and exciting as someone who began working on improving Erugo with important features and security fixes.  I've worked to develop one of two forks, which gained some traction with the Erugo community.  Over the past couple of weeks we've been collaborating, and Dean has pulled things into Erugo upstream.  Dean has placed a focused effort toward making a unified release which incorporates our improvements along with Dean's pending features, functionality and release process improvements.  Dean has done a wonderful job, recently releasing several important versions and taking us up to version 0.5.0 as of this writing.

## Upgrading

### What does it mean for those running a version of RZA-SF/Erugo container?

The good news: Your upgrade to Erugo 0.3.3, or Erugo 0.4.1, should be handled seamlessly.  That said, we (Erugo maintainers) **highly recommend** backing up any data, application configuration and database for your deployment prior to performing your upgrade.  _If you're deploying Erugo as a container, your upgrade experience is simply pulling the Erugo container from ErugoOSS (version 0.3.3 in this example):_

> `docker pull ghcr.io/erugooss/erugo:0.3.3`

 _or_

> `podman pull ghcr.io/erugooss/erugo:0.3.3`

_and, running the container with your existing paths, environment variables and container volumes as applicable._



### Upgrades, the RZA-SF versions to upstream Erugo versions

| RZA-SF container version (upgrade from) | ErugoOSS container version (upgrade to) | Notes |
| --- | --- | --- |
| `erugo-0.2.16-6c61323` | erugo-0.3.2 | Successful, no issues observed<br>_pulled_ `ghcr.io/erugooss/erugo:0.3.2` |
| `erugo-0.2.16-6c61323` | erugo-0.5.0 | Successful, no issues observed<br>_pulled_ `ghcr.io/erugooss/erugo:0.5.0` |
| In progress | In progress | In progress |

#### Incremental rolling upgrades

| RZA-SF container version (upgrade from) | ErugoOSS container version (upgrade to) | Notes |
| --- | --- | --- |
| `erugo-0.2.16-6c61323` with `ErugoOSS/erugo-0.3.2` upgrade applied | erugo-0.4.0 | Successful, no issues observed<br>_pulled_ `ghcr.io/erugooss/erugo:0.4.0` |
| `erugo-0.2.16-6c61323` to `erugo-0.3.2`,`erugo-0.4.0` upgrades applied | erugo-0.4.1 | Successful, no issues observed<br>_pulled_ `ghcr.io/erugooss/erugo:0.4.1` |
| In progress | In progress | In progress |