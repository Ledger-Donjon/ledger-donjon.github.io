---
title: "The Bounty Is Dead. Long Live the Open Bounty"
date: 2026-11-30
excerpt: "How Cerberus commits to its findings with a Merkle tree anchored by OpenTimestamps, giving bug hunters <mark>a verifiable proof of prior knowledge without premature disclosure of the vulnerability.</mark>"
image: /blog/open-bounty-verifiable-proof-of-prior-knowledge/merkle-tree.png
draft: false
---

At a time when finding vulnerabilities is no longer reserved to an elite few, but is becoming accessible to anyone willing and able to use artificial intelligence to search, analyze, and secure code, a new question emerges: **how do we handle a potentially constant stream of discoveries while remaining clear and fair with those who make the effort to focus on our products?**

In our [previous blog post](/blog/ai-security-harness-cerberus/), we explained that, in response to this major shift in offensive and defensive security, the Donjon had invested heavily in AI through **Cerberus**, our platform that continuously analyzes our repositories in search of potential weaknesses. Cerberus also monitors external projects that we consider important to our ecosystem and, more broadly, to the community.

But this race to find vulnerabilities creates a much less technical problem: **who found it first?**

## From Trust to Proof

In the context of a [bug bounty program](/bounty/), one that we deliberately want to keep open, how can we remain fair and transparent to bug hunters while preserving responsible disclosure and, most importantly, without prematurely revealing vulnerabilities that are still being fixed?

We had an example of this only very recently. Someone who appeared relatively new to the field publicly announced that they had discovered an issue in one of our applications, notably claiming that no fix was yet available. The issue had, in fact, already been fixed before the bounty submission was even made. In that particular case, demonstrating the timeline was relatively straightforward: the project is open source, its Git history is public, and the commit history makes it possible to establish precisely what happened and when.

**But not every case is that simple.**

Sometimes, a discovery can come down to just a few hours. Even though we make every effort to turn Cerberus findings into fixes as quickly as possible, a perfectly legitimate question may arise from a bug hunter:

> *“How can I be sure that this fix was not created because of my bounty report?”*

And conversely, how can we demonstrate that a finding had already been identified internally **without revealing its contents before a fix is available to our users?**

This is exactly the problem we wanted to solve.

## Our Good Old Merkle Tree to the Rescue

To address it, we added a new mechanism to Cerberus based on a very familiar cryptographic primitive: **a Merkle tree**. Cerberus now continuously maintains a cryptographic commitment to the findings it discovers.

The goal is obviously not to publish the vulnerabilities themselves. As long as an issue remains unfixed, its contents must stay strictly confidential. Instead, Cerberus creates a cryptographic representation of those findings. Each finding contributes to a leaf in the Merkle tree, and the resulting root acts as a unique fingerprint of the set of findings known to Cerberus at that point in time.

<figure>
  <img
    src="/blog/open-bounty-verifiable-proof-of-prior-knowledge/merkle-tree.png"
    alt="Merkle tree diagram: Cerberus produces eight findings, D1 to D8. Each finding is hashed into a leaf, the leaves are hashed together level by level, and a single root hash, H1234, sits at the top."
  />
  <figcaption>Each finding is hashed into a leaf, and hashes are combined level by level up to a single root. This is a simplified example: it does not reflect the actual size or layout of the Cerberus tree.</figcaption>
</figure>

That root is then **published on GitHub** ([Ledger-Donjon/public-findings](https://github.com/Ledger-Donjon/public-findings)), creating a public and auditable record of the state of the Donjon's research at that point in time. Alongside it, we publish the corresponding **[OpenTimestamps](https://opentimestamps.org/) proof** in the same repository, cryptographically anchoring the root and providing an independently verifiable proof that this exact commitment existed before a given point in time.

<figure>
  <img
    src="/blog/open-bounty-verifiable-proof-of-prior-knowledge/public-commitment.png"
    alt="Publication flow: the Merkle root is stored in a GitHub repository, timestamped through OpenTimestamps, which anchors it in Bitcoin, and the resulting OpenTimestamps proof is committed back to the repository."
  />
  <figcaption>The Merkle root is committed to a public GitHub repository and timestamped with OpenTimestamps, which anchors it in Bitcoin. The resulting proof is committed back to the repository next to the root.</figcaption>
</figure>

In other words, we can prove that **we knew something at a specific point in time**, without having to reveal **what we knew** until it is safe to do so.

Once a finding has been fixed, or when an ambiguity arises around a bug bounty submission, we can disclose the necessary information together with the corresponding Merkle proof.

Anyone can then verify:

- that the finding corresponds to a leaf committed into the Merkle tree;
- that this leaf was part of the published root;
- and that the root existed before the time attested by OpenTimestamps.

This gives us a particularly useful property for a bug bounty program: **a verifiable proof of prior knowledge without premature disclosure of the vulnerability.** This mechanism is not intended to diminish the value of bug hunters' work. Quite the opposite: it allows us to handle ambiguous situations with cryptographic evidence rather than a simple *“trust us, we already knew.”*

And that distinction is becoming increasingly important as the speed of vulnerability discovery, by both humans and AI agents, continues to increase.

We also hope that this mechanism will mostly remain a transitional measure. Cerberus should not merely find bugs. It should allow us to fix them quickly enough that they never reach our users.

## Open Security, Shared Responsibility

In his recent **[“From the CEO: No Compromise”](https://www.ledger.com/blog-no-compromise)** publication, our CEO Pascal Gauthier called on the industry to make responsible disclosure the norm, embrace open standards, and ultimately raise the security bar together.

We believe the Open Bounty is another step in that direction.

As vulnerability discovery becomes faster and increasingly powered by AI, transparency, fairness and collaboration become even more important. And whenever possible, trust should be replaced by something stronger: **verifiable proof**.

Security is a shared responsibility. The researchers challenging our products are part of that effort, and we want to give them the same thing we expect from ourselves: openness, fairness and evidence.

**The bounty is dead. Long live the Open Bounty.**

---

*By Vincent Bouzon, Ledger Donjon*
