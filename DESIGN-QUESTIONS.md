# Open design questions

These questions are for editorial discussion. They are not requirements
of the PvD-aware End System Model.

1. Can the Strong and Weak End System Models be represented as special
   cases of the PvD-aware End System Model?
2. What constitutes a local PvD instance, and what determines its
   identity and lifetime?
3. What are the cardinality and lifetime rules for associations between
   PvDs and network configuration objects?
4. When is PvD selection an input to an operation, and when is it an
   output?
5. How does a host classify incoming packets when multiple PvDs are
   compatible with the available information?
6. At what granularity should a host maintain PvD associations?
7. How should existing operations respond to configuration changes and
   the disappearance of a PvD?
8. Are the conceptual default, unspecified, null, and loopback PvDs from
   the earlier drafts necessary?
9. How should PvD-unaware applications behave?
10. Which configuration information, caches, and other derived network
    state require isolation?
11. How should the model handle tunnels, VPNs, and dependencies between
    PvDs?
12. What logical interfaces should a conforming implementation provide?
13. Which behaviors are necessary for conformance, and which are optional?
