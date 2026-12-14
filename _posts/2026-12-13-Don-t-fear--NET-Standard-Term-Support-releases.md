---
title: "Don’t fear .NET Standard Term Support releases"
permalink: /Don-t-fear--NET-Standard-Term-Support-releases/
#date: 2099-01-15T00:00:00-06:00
#last_modified_at: 2099-01-22
comments_locked: false
toc: false
categories:
  - DevOps
  - DotNet
tags:
  - DevOps
  - DotNet
---

.NET releases a new version in November every year.
Even numbered versions (e.g. .NET 10) are Long Term Support (LTS) releases with 3 years of support.
Odd numbered versions (e.g. .NET 11) are Standard Term Support (STS) releases with 2 years of support.

## Why I was hesitant to adopt STS releases before

Prior to .NET 9, STS releases only came with 18 months of support.
This meant that .NET 7 would go out of support 6 months before .NET 6 did, giving developers less time to update their services to .NET 8 before support ended.

- .NET 8: Released Nov 2023
- .NET 7: Support ends May 2024 (6 months to update to .NET 8)
- .NET 6: Support ends Nov 2024 (12 months to update to .NET 8)

This was the main reason I, and many others, were hesitant to adopt STS releases.
It only gave a 6 month window to update all services from .NET 7 to .NET 8, whereas .NET 6 services had a full year to update.

## Why I happily adopt STS releases now

Since .NET 9, the LTS release and next STS release both end support on the same date (read more on [the 2025 MS announcement](https://devblogs.microsoft.com/dotnet/dotnet-sts-releases-supported-for-24-months/)).

| .NET Version  | Release Date | Support End Date |
| ------------- | ------------ | ---------------- |
| .NET 8 (LTS)  | Nov 2023     | Nov 10, 2026     |
| .NET 9 (STS)  | Nov 2024     | Nov 10, 2026     |
| .NET 10 (LTS) | Nov 2025     | Nov 14, 2028     |
| .NET 11 (STS) | Nov 2026     | Nov 14, 2028     |

So now updating to the next .NET version from an LTS release or STS release both have the same amount of time before support ends.

Every new version of .NET in recent years has come packed with performance and security improvements, and new runtime and tooling features.
It is definitely worthwhile to update when possible.
You can read more about improvements to each version on [the MS .NET release notes docs](https://learn.microsoft.com/en-us/dotnet/core/whats-new/).

Also, recent .NET versions have a good track record of not introducing bugs or breaking changes.
There's the odd breaking change occasionally, but they're usually quick and easy to fix, especially with AI tools these days.
I would say that adopting an STS release is low risk and high reward.

## Conclusion

Depending on how many services you maintain, you may not want to update every service to the new .NET version every year; that process can take a lot of time and effort.
However, you shouldn't hesitate to start on an STS version when creating new services or projects.

One caveat: If you are still deploying applications without using containers (for example, directly on a VM or physical server), be sure your hosting infrastructure has the required .NET runtime installed.

If you were hesitant to adopt STS releases like I was, I hope I have convinced you to reconsider.

Happy coding!

![.NET logo with an upgrade arrow](/assets/Posts/2026-12-13-Don-t-fear--NET-Standard-Term-Support-releases/dotnet-core-logo-with-upgrade-arrow.png)
