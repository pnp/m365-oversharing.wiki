# Introduction
Oversharing isn't a new challenge for organizations using Microsoft 365. It's a challenge that many have tried to tackle for years. With Microsoft 365 Copilot growing in popularity lately, oversharing has become more top of mind because it uses content across the Microsoft 365 tenant as grounding data when it responding to prompts. Microsoft 365 Copilot has access to any data that the user has access to and it's therefore important that data is permissioned appropriately to reduce the risk of users finding and reasoning over the content they shouldn't have access to.

On this page you can learn about the common oversharing scenarios across collaboration workloads in Microsoft 365. Some scenarios described on this page are beyond what the scripts in this repo are capable to assess today. But support for more scenarios will be added in the future. See the [roadmap] page for further details.

# Microsoft Teams

## Public Teams
> The scripts support discovery of public Teams.

Microsoft Teams is heavily used by most organizations that have deployed Microsoft 365. Because of it's popularity it's also the workload where we typically find lots of issues around oversharing. The most common and easily discoverable issue is when an owner has set the Team's privacy to **public**.

![Privacy setting in Microsoft Teams showing the value Public - Anyone in your organization can join](https://github.com/pnp/m365-oversharing/blob/main/assets/microsoft-teams-privacy-public.png)

This will add the "Everyone except external users" claim to the members group of the connected SharePoint site, making it being editable by anyone with a member account in the tenant (not guest). Any files that are added to the Team will be stored in the SharePoint site and accessible at large.

## Ownerless Teams
> The scripts support discovery of ownerless Teams.

While not exclusively an issue related to oversharing, it quickly becomes an important factor when an organization wants to start engaging with it's users to tighten up settings and permissions. When a Team has no owner, who is responsible to making sure settings and permissions are appropriately configured for the Team? Knowing which Teams are ownerless makes it easier to set those aside to establish ownership first.

# SharePoint Online
## Everyone except external users
> Not supported by the scripts, but will be added in the future.

SharePoint Online site permissions are in most cases fairly straightforward when managed at the site level. Standalone SharePoint sites are by default configured to be private, i.e. only invited users have access according to the assigned permission level. 

In some cases the "Everyone except external users" (abbreviated EEEU) claim has been added to the site permissions which makes all the content inheriting from the site permissions accessible by anyone with a member account in the tenant (not guest). In some situations this is perfectly normal, e.g. an IT knowledge base meant to be open for anyone to self-help. But in other situations the presence of the EEEU claim can lead to oversharing.

To discover which sites have been shared with EEEU you will need to enumerate all assigned permissions in the SharePoint site. This can be directly assigned to the claim or through a SharePoint group. This makes discovery a time consuming operation, especially for large tenants with 100,000+ sites.

The EEEU claim can also be used to share objects deeper in the SharePoint object hierarchy, i.e. library, folder, or file. The further down this happens the more contained the oversharing become. A single file will be just that files. But as you higher up in the hierarchy (folder/library) the permissions will apply to multiple files at the time of sharing and any file that is added to the shared location in the future.

The deeper you go to in the SharePoint hierarchy to search for EEEU the longer it will take for the scan to complete and it could also lead to diminishing returns as the scope gets narrower. The biggest oversharing issues are typically at the site or library level.

## Org-wide sharing links (aka CompanyLink or "People in your organization")
> The scripts supports discovery of org-wide sharing links.

OneDrive and SharePoint allows users to share single files and folders, either with specific users or with "People in your organization", without adding people to the site. This makes it very convenient to share files and folders, but it can also lead to oversharing. When choosing an org-wide sharing link anyone with an account in the tenant (not guest) can access the file or folder. The access isn't granted to everyone immediately though. It's granted when user uses the org-wide sharing link for the first time. In the short term this could mean that few people have access through the org-wide link. But the more the link is circulated the risk of oversharing increases.

# Microsoft 365 Groups
## Public Groups
> The scripts support discovery of public M365 Groups.

Before Microsoft Teams was introduced Microsoft 365 Groups provided collaboration that combines conversation and file management. Nowadays Microsoft Teams have far outgrown M365 Groups but there are still tenant that used this collaboration workload at scale historically. The principles of oversharing are the same as for Microsoft Teams. When a group's privacy setting is public, the content in the connected SharePoint site will be available anyone with an account in the tenant.

## Ownerless Groups
> The scripts support discovery of ownerless M365 Groups.

Same principles as for Microsoft Teams. Read the section above.