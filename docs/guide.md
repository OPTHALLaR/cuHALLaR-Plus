# cuHALLaR+ user guide

[Overview](../README.md) · [Worked examples](../examples/README.md) · [Options](#command-line-options) · [Output](#reading-the-output)

This guide follows *A User Manual for HALLaR+ and cuHALLaR+* by Jacob M. Aguirre, Renato D. C. Monteiro and Arnesh Sujanani (December 12, 2026). The commands assume `bin/hallar_u_gpu` is installed and the working directory contains `examples/`.

## Preparing a model

For a real SDP with $m$ equations, let $C$ be the objective matrix and $A_i$ the matrix of row $i$. The solver minimizes $C\bullet X$ subject to $A_i\bullet X=b_i$ and $X\succeq 0$. The input format determines how the coefficients in the file correspond to these matrices.

### Sparse SDPA

In a `.dat-s` file, the first four lines specify the row count, block count, signed block sizes and right-hand side. For $d>0$, the size $d$ denotes a positive semidefinite (PSD) block of order $d$, and $-d$ denotes $d$ nonnegative variables.

Each subsequent record has the form `matrix block row column value`. Matrix 0 is the objective. Block, row and column indices start at 1. **Store each upper-triangular nonzero once.** The reader supplies the symmetric entry and skips lower-triangular records.

For file matrices $F_i$, the solver uses $C=-F_0$. It negates both sides of each equality and keeps the signs of inequalities and conic rows. For example, a scalar inequality means $F_i\bullet X\leq b_i^{\mathrm{raw}}$. To recover multipliers for the original SDPA row signs, negate only the equality multipliers.

See [the seven-line SDPA example](../examples/README.md#first-example) and [a model with two PSD blocks](../examples/blocks.dat-s).

### Hybrid Sparse Low-Rank

An HSLR file uses the model's signs directly. The first two lines contain `m n` and the $m$ entries of $b$. For full-cone problems, begin the matrix records on line three. Set $A_0=C$. Each matrix admits the decomposition

$$
A_i = A_i^{\mathrm{sp}} + P_i D_i P_i^\top.
$$

| Record | Data that follow |
| --- | --- |
| `i SP` | Upper-triangular triplets `row column value` with one-based indices. |
| `i LR` | One line per column of $P_i$, followed on that line by a semicolon and the corresponding column of $D_i$. |
| `0 KR n1 n2 count` | A `weights` line and pairs of left (`c`) and right (`b`) factors, each stored as `dense` or `diag`. |

Place `SP` before `LR` for the same matrix. A symmetric core $D_i$ can be indefinite. Real objectives also admit sums of weighted Kronecker products $R_j\otimes L_j$ with $n=n_1n_2$. See [hybrid.hslr](../examples/hybrid.hslr) and [kron.hslr](../examples/kron.hslr).

### Complex Hermitian models

Use `.dat-c` or `.hslr-c` for complex Hermitian data. Supply the upper triangle with a real diagonal and keep $b$ real. In HSLR, enter complex numbers without internal spaces, as in `1-2j`. Use a Hermitian core with the conjugate transpose in the low-rank term. Complex models require the full-cone solver. See [hermitian.hslr-c](../examples/hermitian.hslr-c).

## Specifying constraints

By default all rows are equalities. With `--n-equalities N`, rows 1 through $N$ are equalities and the remaining rows are scalar inequalities. For general cone constraints, use `--constraint-cones` instead. List the groups in row order and cover all $m$ rows.

For each group, let $g$ be its part of the residual $\mathcal{A}(X)-b$.

| Group | Rows | Condition |
| --- | ---: | --- |
| `eq:N` | $N$ | $g=0$ |
| `nonneg:N` | $N$ | $g\leq 0$ |
| `soc:D` | $D\geq 2$ | $g_1+\lVert(g_2,\ldots,g_D)\rVert_2\leq 0$ |
| `psd:N` | $N(N+1)/2$ | $M\preceq 0$, with $g$ stacking its upper triangle by columns and scaling off-diagonal entries by $\sqrt{2}$ |

For example, `--constraint-cones eq:2,nonneg:3,soc:4,psd:2` partitions 12 rows into two equalities, three scalar inequalities, a four-row second-order cone and a two-by-two semidefinite constraint.

On the GPU, second-order and semidefinite constraint groups require real sparse data. When using `--constraint-cones`, include any trace bound as the last inequality row, count it in $m$ and append `nonneg:1` to the partition. Omit the separate scalar bound in the HSLR header.

### Trace bounds

No trace normalization is necessary. For real equality-constrained problems, a positive scalar $\tau$ on the third line of an HSLR file selects the trace-bounded solver with $\mathrm{Tr}(X)\leq\tau$. These two commands specify the same bound.

```sh
./bin/hallar_u_gpu examples/bounded.hslr
./bin/hallar_u_gpu examples/free.hslr --trace-bound 4
```

With scalar inequalities, use `--trace-mode inequality` together with `--n-equalities N` to enforce an embedded bound as an additional inequality. Replacing a bound with an equality can exclude optimal solutions.

## Command-line options

| Option | Meaning for a general full-cone SDP |
| --- | --- |
| `--eps E` | Relative primal feasibility, complementarity and dual feasibility tolerance. Default `1e-5`. |
| `--eps-gap G` | Relative objective gap tolerance. Default `1e-5`, independent of `--eps`. |
| `--maxiter N` | Maximum number of outer iterations. |
| `--time-limit T` | Time limit in seconds. Default `3600`. |

```sh
./bin/hallar_u_gpu examples/blocks.dat-s --eps 1e-4 --eps-gap 1e-4 --time-limit 300
```

### Scaling

Multiplying the constraint map and right-hand side by $a>0$ and the objective by $c>0$ preserves the primal solutions. It scales the equality multiplier by $c/a$ and the dual slack and optimal value by $c$. The solver reports full-cone results in the supplied units. Relative errors can change under scaling.

## Reading the output

For a general SDP or QAP run, check the final `Status`. Exit code `0` indicates convergence and `2` indicates a limit was reached without convergence. A limit does not establish infeasibility.

| Field | Interpretation |
| --- | --- |
| `KKT_STATS` | Filename, backend, relative primal infeasibility, complementarity, dual infeasibility and a convergence flag (`1` or `0`). |
| `Tested objective gap` | The relative objective gap and its tolerance, reported separately from the three residuals. |
| `RESULT` | Filename, backend, seconds, primal value, relative primal infeasibility, factor width and trace. This record can appear even when a limit was reached. |

For a full-cone equality model, let $P=C\bullet X$, $D=-b^\top p$ and $S=C+\mathcal{A}^*(p)$. The relative objective gap is $|P-D|/(1+|P|+|D|)$. Complementarity uses $|S\bullet X|$ in the numerator, so the two tests can differ at an approximately feasible point.

For trace-bounded runs, use the final primal value in `RESULT` because intermediate objectives may be normalized. For QAPLIB, the last field of `QAP_OBJECTIVE` reports the primal value in original units. The [quadratic assignment example](../examples/README.md#quadratic-assignment) explains the distinction between the relaxation and a feasible permutation.

## Phase retrieval

For coded diffraction, supply your own `.phr` file. The solver recognizes the `HALLARPR` header and applies the PhaseLift operators using FFTs. Store all fields consecutively in little-endian order. A complex number consists of two doubles, real part first.

| Field | Contents |
| --- | --- |
| Header (32 bytes) | Eight ASCII bytes `HALLARPR`, four signed 32-bit integers (version `1`, signal length $n$, mask count $L$, flags) and a double for the initial trace estimate. |
| Masks | $nL$ complex values, one mask at a time. |
| Measurements | $nL$ nonnegative doubles ordered by mask and then frequency. |
| Optional reference signal | $n$ complex values when the flags field is `1`. Use `0` when absent. |

The trace estimate sets the initial scale without imposing a constraint. A nonpositive estimate asks the solver to infer the scale from the data. This requires positive total measurement intensity and at least one nonzero mask entry at every signal coordinate. For a file named `signal.phr`, the first command reads the data and the second solves the problem and exports the primal factor and multiplier.

```sh
./bin/hallar_u_gpu signal.phr --read-only
./bin/hallar_u_gpu signal.phr --eps 1e-5 --primal_out=Y.txt --dual_out=p.txt
```

Check **`status = 1 (converged)`**. PhaseLift can exit with code `0` before convergence. The tolerance `--eps` applies to the absolute residual norm, dual slack eigenvalue violation and absolute complementarity.

Read `Y.txt` column by column after its dimensions. Split the first and last $n$ rows into $V$ and $W$ and set $U=V+\mathrm{i}W$. The lifted solution is $X=UU^*$. The exported multiplier $q$ in `p.txt` uses the residual $b-\mathcal{A}(X)$, so the slack is $I-\mathcal{A}^*(q)$.
