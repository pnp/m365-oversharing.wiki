# Introduction
Oversharing isn't a new challenge for organizations using Microsoft 365. It's a challenge that many have tried to tackle for years. With Microsoft 365 Copilot growing in popularity, oversharing has become more top of mind lately because it uses data across the Microsoft 365 tenant as grounding when it responds to prompts. Microsoft 365 Copilot has access to any data that the user has access to and it's therefore important that data is permissioned appropriately to reduce the risk of users finding content they shouldn't have access to.

On this page you can learn about the common oversharing scenarios across collaboration workloads in Microsoft 365. Some scenarios described on this page are beyond what the scripts in this repo are capable to assess today. But support for more scenarios will be added in the future. See the [roadmap] page for further details.

# Microsoft Teams

## Public Teams
> The scripts support discovery of public Teams.

This collaboration workload is heavily used by most organizations that have deployed Microsoft 365. Because of it's popularity it's also the workload where we typically find lots of issues around oversharing. The most common and easily discoverable issue is when an owner has set the Team's privacy to **public**. This will add the "Everyone except external users" claim to the members group of the connected SharePoint site, making it being editable by anyone with a member account in the tenant (not guest). Any files that are added to the Team will be stored in the SharePoint site and accessible at large.

## Ownerless Teams
> The scripts support discovery of ownerless Teams.

While not exclusively an issue related to oversharing, it quickly becomes an important factor when an organization wants to start engaging with it's users to tighten up settings and permissions. When a Team has no owner, who is responsible to making sure settings and permissions are appropriately configured for the Team? Knowing which Teams are ownerless makes it easier to set those aside to establish ownership first.

# SharePoint Online
## Everyone except external users
> Not supported by the scripts, but will be added in the future.

SharePoint Online site permissions are in most cases fairly straightforward when managed at the site level. Standalone SharePoint sites are by default configured to be private, i.e. only invited users have access according to the assigned permission level. 

In some cases the "Everyone except external users" (abbreviated EEEU) claim has been added to the site permissions which makes all the content inheriting from the site permissions accessible by anyone with a member account in the tenant (not guest). In some situations this is perfectly normal, e.g. an IT knowledge base meant to be open for anyone to self-help. But in other situations the presence of the EEEU claim can lead to oversharing.

To discover which sites have been shared with EEEU you will need to enumerate all assigned permissions in the SharePoint site. This can be directly assigned to the claim or through a SharePoint group. This makes discovery a time consuming operation, especially for large tenants with 100,000+ sites.


