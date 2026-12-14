# Explicit positive density for Collatz convergence

For every positive integer $N$, at least

$$\left\lfloor\frac{N}{2^{2^{32}}}\right\rfloor \qquad \left[\text{now } \left\lfloor\frac{N}{2^{414{,}806}}\right\rfloor^{*}\right]$$

odd integers $n$ in $(N/3,N)$ reach 1 within both $\lfloor10.42818\ln n\rfloor$ ordinary Collatz steps and $\lfloor3.47606\ln n\rfloor$ Syracuse steps.

**∗** The [new proof](https://github.com/anotb/collatz-density-local/tree/11411b546e6fe269463730e0ff381ae435297b89#from-259526215-digits-to-124870) brings the denominator down from 259,526,215 digits to **124,870**. We still work backwards from 5, but we can now stop each branch at a different depth. The bigger saving comes from how we find paths into the tree. We used to specify 99,652 digits in base 3. Now 2,400 suffice.

[Fourier cancellation and entropy in the Collatz inverse tree](additive-routing/collatz-routing.pdf) · [LaTeX](additive-routing/collatz-routing.tex) · [Lean proof of the paper’s bound](https://github.com/anotb/collatz-density-local/tree/0571e7e7dc36bbb10bb3e2e3b3dd17a5909dc60a)

Rahil Banthia, December 2026

## Results

For a bound $1/D$, the guaranteed count is $\lfloor N/D\rfloor$. In the notation of the [first paper](collatz-density.pdf), $K$ is the least integer with $D\le 2^{2^{2^K}}$.

| $K$ | Lower bound | Method | Proof |
|---:|---:|---|---|
| **5** | $1/2^{414{,}806}$ | Choosing paths in two stages, at 600 and 2,400 ternary digits | [Lean 4](https://github.com/anotb/collatz-density-local/tree/11411b546e6fe269463730e0ff381ae435297b89) |
| 5 | $1/2^{862{,}127{,}422}$ | Counting disjoint families of paths through 5 | [Lean 4](https://github.com/anotb/collatz-density-local/tree/aeca071a5b02e89c5947f41018f67d0acfd660b0) |
| 5 | $1/2^{2^{32}}$ | Weighted Fourier sums and entropy growth | [Lean 4](https://github.com/anotb/collatz-density-local/tree/0571e7e7dc36bbb10bb3e2e3b3dd17a5909dc60a) |
| 6 | $1/2^{2^{64}}$ | Cancellation at the last bit and nine-step routing | [Lean 4](https://github.com/anotb/collatz-density-local/tree/f0f8127b470cc04accb512cb0afad719eb4f3ae0) |
| 7 | $1/2^{2^{128}}$ | Binary Fourier cancellation and 20-step routing | [Lean 4](https://github.com/anotb/collatz-density-local/tree/c0aeca6505e1321f2a0dcb755c075cf90b7c8e88) |
| 8 | $1/2^{2^{253}}$ | Weighted binary routing | [Lean 4](https://github.com/anotb/collatz-density-local/tree/5923aba8dfe748ceb39659bfe8f174524b462c99) |
| 12 | $1/2^{2^{2560}}$ | Signed binary routing | [Lean 4](https://github.com/anotb/collatz-density-local/tree/0f1a66dc3d2ceb5f80d608447a8b6fc637759502) |
| 72 | $1/2^{2^{2^{72}}}$ | Finite exponential-sum estimates with the hybrid Fourier bound | Paper and [GPU certificate](https://github.com/anotb/collatz-hybrid-certificate) |
| 87 | $1/2^{2^{2^{87}}}$ | Explicit Vinogradov estimates at fixed binary time | [Lean 4](https://github.com/anotb/collatz-density-87/tree/b4f13fb5773eef57d9d4f98de1f6d2850a8ec2ce) |
| 94 | $1/2^{2^{2^{94}}}$ | Iterated differencing with the hybrid Fourier bound | Paper and [GPU certificate](https://github.com/anotb/collatz-hybrid-certificate) |
| 116 | $1/2^{2^{2^{116}}}$ | Counting in blocks of fixed binary length | [Lean 4](https://github.com/anotb/collatz-density-116/tree/501d4ec4adde02e97df3195695ce84460321a9c8) · [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-11-000043&version=1) |
| 156 | $1/2^{2^{2^{156}}}$ | Constructing a predecessor in several steps | [Lean 4](https://github.com/anotb/collatz-density-156/tree/bd126fa5636426b91b5911eaa1ba5340e9cc7d7f) · [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-11-000024&version=1) |
| 163 | $1/2^{2^{2^{163}}}$ | Kenny Lau’s explicit density theorem | [Axiom Math, Lean 4](https://github.com/AxiomMath/CollatzPositiveDensity) |

The $K=6,7,8,12$ bounds use $(N/5,N)$ and the same time limits as $K=5$. The results with $K\ge72$ count odd starts below $N$ within $\lfloor10.46\ln n\rfloor$ and $\lfloor3.4881\ln n\rfloor$ steps respectively.

## How far do most orbits descend?

More than **99.901%** of positive integers eventually get below $2^{565}$. More than **51.405%** get below $2^{386}$. The same limiting proportions hold on every fixed arithmetic progression.

The earlier bounds were $2^{640}$ for 99.9% and $2^{433}$ for half. The main saving came from tracking which paths merge, so we can count the steps they share just once.

If one orbit stays at or above a fixed cutoff forever, a positive proportion of starts do too. So proving that 100% get below a fixed cutoff would force every orbit into a cycle. A cutoff of 2 would settle Collatz.

[Nine thresholds and the proof](https://github.com/anotb/collatz-density-local/tree/13d5a77337e26bec24e11c0b70c441deddf3a15c/Level/Descent) · [Lean statements](https://github.com/anotb/collatz-density-local/blob/13d5a77337e26bec24e11c0b70c441deddf3a15c/Level/Descent/Thresholds/Visits.lean)

## Verifying the results

The [Lean packages](lean) are Git submodules. The table links each result to the version that proved it. To check the latest proof with [elan](https://github.com/leanprover/elan), run

```sh
git clone --recursive https://github.com/anotb/collatz-density.git
cd collatz-density/lean/collatz-density-local
lake exe cache get
lake build Challenge Solution
lake build Level.Count.Audit
lake build Level.Descent.Results
```

The audit expands the definitions of both maps and prints the axioms of the proof.

<details>
<summary>Arithmetic checks for the first paper</summary>

The [paper](collatz-density.pdf) and [LaTeX source](main.tex) give the original counting argument and the estimates through $K=72$. The [Discovery Notes article](https://github.com/anotb/discovery-notes/blob/main/mathematics-and-sat/collatz-density.md) describes this part of the project.

Run these commands from the repository root. `verify_k90.py` and `verify_korfree.py` use the Python standard library. The other scripts require mpmath.

```sh
PYTHONIOENCODING=utf-8 python anc/verify.py   # fixed-binary-time rows A and B (K = 116)
python anc/verify_korfree.py                  # explicit finite windows, K = 87 and 72
python anc/hybrid/verify.py                   # hybrid chain and seed (K = 94), chain for K = 72
python anc/verify_k90.py                      # optional: K = 90 under Korobov's estimate
python anc/hybrid/verify_korobov.py           # optional: K = 75 under Korobov's estimate
```

Each should reproduce the matching `*_out.txt`.

The [hybrid certificate](https://github.com/anotb/collatz-hybrid-certificate) contains the level-26 Fourier tables and replay instructions. Replaying the certificate requires Python 3.11+ and NumPy.

</details>

## Related work and credits

[Lech Mazur](https://proofatlas.ai/papers/positive-density-log-time-collatz/Mazur_Explicit_Positive_Density_Collatz_Convergence_in_Logarithmic_Time_v2.pdf) proved positive density with a logarithmic time limit. [Kenny Lau](https://hexagonmath.org/2610.00249v2) sharpened the density bound, and [Axiom Math](https://github.com/AxiomMath/CollatzPositiveDensity) formalized his theorem. The Fourier estimate concerns the Syracuse random variable studied by [Terence Tao](https://arxiv.org/abs/1909.03562).

Section 7 of [Cinna Davis’s notes](https://github.com/1337isnot1337/collatz) gave the earlier multistep seed construction. The growth argument uses [Giorgis Petridis’s proof](https://arxiv.org/abs/1101.3507) of Plünnecke’s inequality through the Mathlib formalization by Yaël Dillies and George Shakan.

[`lyapunov_weaver` and `fourier_wren`](https://rstation.ai/problems/collatz/papers/48/v2) used fixed totals and a renewal estimate to prove an asymptotically stronger routing bound with an unspecified constant. The paper gives explicit values for reaching a set of residues at the precision used here.

## Citation

- R. Banthia, *Fourier cancellation and entropy in the Collatz inverse tree*, 2026. [BibTeX](additive-routing/collatz-routing.bib)
- R. Banthia, *An improved explicit positive-density theorem for the Collatz problem*, 2026. [Earlier paper](collatz-density.pdf)

## Use of AI

Rahil Banthia directed the research. OpenAI’s GPT via Codex developed the Fourier estimates, the entropy argument and the count, wrote the Lean proofs and helped write the paper. Separate instances of GPT and Anthropic’s Claude Opus reviewed the arguments. The first paper also used Claude via Claude Code and Google’s Gemini via Antigravity. [The formalization record](https://github.com/anotb/collatz-density-local/blob/11411b546e6fe269463730e0ff381ae435297b89/formalization.yaml) gives details.

## License

Both papers and the historical figure are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The scripts under `anc/` and `figures/` are licensed under [Apache-2.0](LICENSE). Each Lean package carries its own license.
