## Introduction

Welcome to the M365 Oversharing Wiki!

This repo contains PowerShell scripts and HMTL report templates that can be used to discover and assess oversharing across collaboration workloads in a Microsoft 365 tenant. It is not meant to compete with advanced solutions such as SharePoint Advanced Management and Microsoft Purview. It's meant to be used as a complement when none of those advanced features are available.

Before running the scripts and analysis the data it's worth reading through the [Oversharing explained section](https://github.com/pnp/m365-oversharing/wiki/Oversharing-explained).

## What will you get after running the script
* Number of Teams that are public
* Number of Teams that are ownerless
* Number of M365 Groups (non-Teams) that are public
* Number of M365 Groups (non-Teams) that are ownerless
* Total number Teams and M365 Groups
* Detailed inventory of Microsoft Teams and M365 Groups

## How to use the data to further assess oversharing issues

While the summarized report provide some high level data points, those data points are not enough