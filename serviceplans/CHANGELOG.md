# Osysharp.Organizations.ServicePlans — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AccountOwnerOf(org)` → `org.AccountOwner()`
  - `AccountTeamOf(org)` → `org.AccountTeam()`
  - `AddToAccountTeam(org, …)` → `org.PutOnAccountTeam(…)`
  - `DefaultTier()` → `OrganizationTier.DefaultTier()`
  - `EntitlementsOf(org)` → `org.CurrentEntitlements()`
  - `IsVipPerson(…)` → `VipMembership.IsVip(…)`
  - `MarkVip(org, …)` → `org.MarkVip(…)`
  - `SetAccountOwner(org, …)` → `org.SetAccountOwner(…)`
  - `TierOfAccount(…)` → `OrganizationTier.OfAccount(…)`
  - `UnmarkVip(org, …)` → `org.UnmarkVip(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Organizations.ServicePlans@1;`, then the calls above.
