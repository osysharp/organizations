# Osysharp.Organizations — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AddDomain(org, …)` → `org.ClaimDomain(…)`
  - `DomainOf(…)` → `MailDomain.OfAddress(…)`
  - `GrantIn(org, …)` → `org.Grant(…)`
  - `HoldsIn(…)` → `MembershipRole.IsHeldBy(…)`
  - `IsPublicMailDomain(…)` → `MailDomain.IsPublic(…)`
  - `Join(org, …)` → `org.Admit(…)`
  - `JoinByDomain(…)` → `Membership.JoinByDomain(…)`
  - `Leave(org, …)` → `org.Release(…)`
  - `OrganizationByDomain(…)` → `Organization.ForAddress(…)`
  - `OrganizationsOf(…)` → `Organization.JoinedBy(…)`
  - `RemoveMember(org, …)` → `org.TakeOut(…)`
  - `RevokeIn(org, …)` → `org.Revoke(…)`
- The policy `IsOrganizationMember` is a member of `Membership`: write `allow … when Membership.IsOrganizationMember where IsMemberOf(…)`. `IsMemberOf` and `HoldsRoleIn` keep their names.
- No longer public, so a project cannot call them: `ApplyRemoval(…)`, `NewMembership(…)`, `PersonNameOf(…)`, `RemovalProblem(…)`, `RuleRefusal(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Organizations@1;`, then the calls above.
