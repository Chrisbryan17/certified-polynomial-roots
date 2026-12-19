# Certified polynomial roots | CPR-001

Approximate roots and certified roots are different deliverables. In CPR-001, the numerical stage proposed candidate roots and the separate exact-arithmetic stage checked the certificates. Speeding up the verifier did not change what counted as a successful certificate.

- **9.7–17.5×** faster verification than the project's earlier rational-arithmetic verifier on matched candidate disks in the archived comparison.
- A **degree-48** example was certified at **256-bit accuracy**.
- **FLINT led the hardest end-to-end case tested.** The verifier speedup is not a claim to a faster general-purpose solver.

A useful rerun compares old and new verifiers on identical disks, and compares complete solvers separately after checking equivalent precision and correct certificates.

This case study is a summary of recorded numerical experiments. It does not include the exact verifier source, degree-48 inputs, or original timing logs yet.
