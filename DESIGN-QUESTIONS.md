# Open design questions

These questions are for editorial discussion. They are not requirements
of the PvD-aware End System Model.

1. Can the Strong and Weak End System Models be represented as special
   cases of the PvD-aware End System Model?

   **Partially addressed.** Example configurations illustrate both
   behaviors. Formal equivalence remains open.

2. What constitutes a local PvD instance, and what determines its
   identity and lifetime?

   **Open.** Distinguish local instance identity from an advertised PvD
   ID. A PvD can persist independently of external connectivity. The
   rules for creating, merging, retaining, and removing local PvD
   instances remain open.

3. What are the cardinality and lifetime rules for associations between
   PvDs and network configuration objects?

   **Partially addressed.** Objects can participate in multiple PvDs.
   Interface attachments can be configuration objects. Association
   lifetimes require further specification.

4. When is PvD selection an input to an operation, and when is it an
   output?

   **Partially addressed.** Selection and use are separate aspects of
   an operation. A required PvD constrains eligible configuration.

5. How does a host classify incoming packets when multiple PvDs are
   compatible with the available information?

   **Partially addressed.** Exclusive interface assignments and existing
   flow state can assist classification. Ambiguous ingress remains open.

6. At what granularity should a host maintain PvD associations?

   **Open.** The model does not impose a single granularity.

7. How should existing operations respond to configuration changes and
   the disappearance of a PvD?

   **Partially addressed.** Loss of external connectivity need not remove
   locally provisioned configuration or the PvD itself.

8. Are the conceptual default, unspecified, null, and loopback PvDs from
   the earlier drafts necessary?

   **Partially addressed.** The current model does not need a distinguished
   loopback PvD. The default, unspecified, and null PvDs remain open.

9. How should PvD-unaware applications behave?

   **Open.**

10. Which configuration information, caches, and other derived network
    state require isolation?

    **Partially addressed.** The host considers whether resolver
    configuration and cached DNS information apply to the requested PvD.

11. How should the model handle tunnels, VPNs, and dependencies between
    PvDs?

    **Open.**

12. What logical interfaces should a conforming implementation provide?

    **Open.**

13. Which behaviors are necessary for conformance, and which are optional?

    **Open.**

14. How should IPv6 scope zones, link-local communication, and network
    configuration bootstrap interact with PvDs?

    **Open.**

15. Under what conditions can configuration information or derived state
    be reused across PvDs?

    **Open.**

16. How should a host resolve overlapping listener bindings and ambiguous
    local delivery?

    **Open.**

17. Which operations require a common PvD for all participating
    configuration objects, and which can legitimately use several PvDs?

    **Open.**

18. Should a general-purpose PvD provide local communication by default,
    and what exceptions are appropriate?

    **Open.**
