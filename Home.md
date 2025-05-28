# Introduction

Welcome to the M365 Oversharing Wiki!

This repo contains PowerShell scripts and HMTL report templates that can be used to discover and assess oversharing across collaboration workloads in a Microsoft 365 tenant. 

> Note: These scripts are not meant to compete with advanced solutions such as SharePoint Advanced Management and Microsoft Purview. They are meant to be used as an alternative when none of those advanced features are available.

Before getting start running the scripts and analysing the data it's worth reading through the [Oversharing explained section](https://github.com/pnp/m365-oversharing/wiki/Oversharing-explained). This will help you interpret the data available after running the scripts.

# What will you get after running the script
1. Number of public Teams 
1. Number of ownerless Teams
1. Number of public M365 Groups
1. Number of ownerless M365 Groups
1. Total number Teams and M365 Groups
1. Detailed inventory of Microsoft Teams and M365 Groups

# How to use the data to further assess oversharing issues
## Summary report (Report.html)
A summary report covering item 1-5 above can be viewed using the provided HTML report template. This report shows some high level data points that you can drill down further into using the detailed inventory. You can draw immediate conclusions from the ownerless Teams and M365 Groups data points. If these numbers are substantial then you should consider configuring the [Ownerless groups policy](https://learn.microsoft.com/en-us/microsoft-365/admin/create-groups/ownerless-groups-teams?view=o365-worldwide) to help remediate this issue.

included in the output folder has more metadata that allows you to find patterns across your estate, hopefully leading to a filtered dataset that can be used for taking action.