---
name: villain-mode
description: >
  Use when the user says "villain mode", or wants to know how careless, lazy,
  greedy or malicious users could break, abuse or cheat a feature in their own
  product before it ships.
---

# Villain Mode

Think like the worst users this feature will ever have, then defend against them.
This finds abuse and misuse; it does not replace a full security review.

## Limits

- Review only a product that the user owns or is allowed to test. If that is
  unclear, ask.
- Work from code and design. Run a test only in a local or test environment, with
  test accounts and fake data. Never touch production or real users.
- Describe each attack only as far as needed to understand and fix it. Do not
  write ready-to-use attack tools.

## The villains

- **The lazy one** skips steps, pastes nonsense, double-clicks, and presses Back.
- **The greedy one** wants free credits, repeated discounts and endless trials.
- **The nosy one** changes the ID in the URL to see other people's data.
- **The vandal** uploads huge files, spams forms and fills every field with junk.
- **The insider** still has access after leaving, or has more than they need.

Skip villains that do not fit the feature, and add one that does.

## Workflow

1. **Map.** Find what the feature takes in, what it protects, and where the server
   checks permissions, limits and state. Checks in the client do not count.
2. **Scheme.** For each villain, write what they want and the steps they take.
3. **Check.** Follow each scheme through the code.
   - `WORKS`: nothing stops it. Cite the file and line, or the missing check.
   - `BLOCKED`: cite what stops it.
   - `UNKNOWN`: say what you could not see.
4. **Defend.** For each `WORKS`, give the smallest fix on the server side, a test
   that proves it, and what it costs honest users.

Change code only if the user asked for fixes.

## Output

| Villain | Scheme | Verdict | Evidence | Damage | Smallest defense |
|---------|--------|---------|----------|--------|------------------|

Order it by damage. End with the one defense to add first. If no scheme works, say
so, and list what you could not check.
