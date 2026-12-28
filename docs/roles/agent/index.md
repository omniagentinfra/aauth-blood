# Agent

An agent is an HTTP client that acts for a person. It holds a signing key and an agent token, issued by its [agent provider](../agent-provider/index.md), that binds the key to the agent's identifier, `aauth:local@domain` (Protocol §5).

!!! note "Not implemented yet"

    The SDK does not implement the agent yet. Milestone B adds request signing, the token exchange with a person server, deferred responses, revocation handling and delegation. Milestone C adds the agent's clients for missions, permission and audit, and for enrollment at a hosted agent provider.

## What an agent does

- It signs every request and presents one token in the `Signature-Key` header under the `jwt` scheme. It presents its agent token to a person server, an agent provider, or a resource that decides on agent identity or runs its own authorization. It presents a person token or an auth token where a resource needs the person's identity or an authorization (Protocol §11.3.2, §11.3.3).
- It satisfies the requirements a resource raises: it presents its agent token, sends the person to an interaction URL, gets a person token, or carries a resource token to its person server for an auth token (Protocol §6, §11.6).
- It checks a resource token before carrying it to its person server (Protocol §6.7.3), and checks that an auth token names the right resource and its own key (Protocol §9.4.4).
- It polls deferred responses until they resolve (Protocol §11.8).
- It should refresh an agent token, person token or auth token when fewer than five minutes remain before it expires, starting with the agent token, so no token lapses in the middle of a task (Protocol §7.9).
- When it has a person server, its agent token carries the `ps` claim, and it can use the person server's interaction and permission endpoints. Under a mission, it can also use the audit endpoint (Protocol §4.5, §7.6 to §7.8, §8).
- It can run sub-agents and obtain their tokens from its person server on their behalf (Protocol §10.2).

The [protocol overview](../../how-aauth-works.md) shows how these steps fit the five resource access modes.
