# Key decisions

| Decision | Why | Trade-off accepted |
|---|---|---|
| Build on Ory instead of writing identity software | Identity engines are security-critical and mature; the value is in policy and experience | Bound to Ory's configuration model and upgrade path |
| Auth is the only place with a sign-in form | One rule and one fix in one place instead of forty-five | Every product depends on one service being up |
| One policy service behind Oathkeeper's session authenticator | One line of config gates every authenticated rule; the alternative was an authorizer on several hundred rules | The gate is on the path of every request, so latency matters |
| Session gate fails open, app isolation fails closed | "Unenforced for a minute" is smaller than "nobody can sign in"; a false approval on isolation is one customer reading another's users | Brief windows of weaker enforcement on the session path |
| Cache successful gate checks for 10 s | Kratos latency made ordinary slowness read as a logout | A revoked session can live up to 10 s |
| Key the cache on the session, not on every cookie | Other cookies change per browser and defeat the cache | Needs the cookie name configured |
| Two separate instances, not one with a switch | Kratos enables sign-in methods per instance, not per application; a method left enabled stays reachable on the API whatever the page draws | Two deployments, two sets of secrets |
| Keep the identity id when migrating an account | Every product keys data on it; a second identity orphans everything | Migration must also write the OIDC credential |
| Refusals name no other application | Naming the owner tells one customer that a person uses another's product | Less helpful error text |
| Pairwise subject ids for customer apps | Two customers comparing notes cannot tell they share a user | Cannot correlate users across apps |
| Hand the application dashboard to the cloud console | Auth is one service among several there, with end users and webhooks it never had here | A redirect from the old path |
| Linters for the rules (glob and sign-in convention checkers) | Rule mistakes cost outages | Extra checks before shipping an edge change |
