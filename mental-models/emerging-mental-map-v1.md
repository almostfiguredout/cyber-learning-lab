# Emerging Cybersecurity Mental Map — V1

## Why this map exists

One of my biggest difficulties in learning cybersecurity is not necessarily understanding individual concepts, but knowing how they connect during an investigation.

I might recognise SMB, LDAP or Kerberos without knowing which mechanism matters in a particular situation, or what evidence I should investigate next.

This is my first attempt to organise that fragmented knowledge into a usable mental model.

## 1. The emerging map

```mermaid
flowchart TD
    A["Connectivity: IP, MAC, Subnets, ARP"]
    B["Services: SMB, HTTP, SSH, SQL"]
    C["Identity: LDAP, NTLM, Kerberos, Certificates"]
    D["Authority: ACLs, Groups, Privileges"]
    E["Trust Boundaries: Execution, Delegation, Data Access"]
    F["Investigation: Evidence, Hypothesis, Test, Result"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -.-> A
```

This is a conceptual investigation map, not an OSI model or a fixed attack sequence. The mechanisms can interact in multiple directions.

## 2. Questions behind the mechanisms

| Mechanism | Investigation question |
|---|---|
| Connectivity | Who can communicate? |
| Services | What is exposed? |
| Identity | How is identity established? |
| Authority | What am I allowed to do? |
| Trust boundaries | Which trust assumption can fail? |
| Investigation | What does the evidence actually support? |

## 3. Connections I am exploring

### Connectivity → Services

Network reachability allows systems to communicate, but does not necessarily mean that a particular service is accessible.

### Services → Identity

Some services require authentication, while others permit anonymous or unauthenticated access.

### Identity → Authority

Establishing an identity is different from determining what that identity is permitted to do.

Directory lookup, authentication and authorization are related but distinct mechanisms.

### Authority → Trust boundaries

Permissions, execution contexts and delegation influence what resources an identity can access and which actions it can perform.

### Trust boundaries → Investigation

Understanding the intended boundary helps me formulate hypotheses about unexpected behaviour and identify evidence worth investigating.

## 4. What I still need to validate

- Can I predict the difference between local and routed network delivery?
- Can I interpret service discovery results without immediately consulting a walkthrough?
- Can I distinguish directory lookup, authentication and authorization in practice?
- Can I explain why a particular identity is allowed or denied access?
- Can I recognise a familiar mechanism in an unfamiliar environment?

## 5. How I intend to test this map

1. Revisit a previously studied authorized lab without immediately opening its walkthrough.
2. Record the available evidence.
3. Form my own hypothesis.
4. Identify the missing technical knowledge.
5. Study and test that specific mechanism.
6. Update the map based on what actually happened.
7. Attempt to transfer the understanding to another scenario.

## 6. Limitations

This map reflects my current understanding and is intentionally incomplete.

It is not a comprehensive cybersecurity framework. Its usefulness in independent investigations has yet to be established.

Future versions will document corrections, additional relationships and practical evidence.

## Feedback

If you have experienced a similar gap between recognising cybersecurity concepts and applying them independently, I would be interested in hearing how you approached it.

What important relationship is missing from this map?

---

Still figuring things out.

— almostfiguredout
