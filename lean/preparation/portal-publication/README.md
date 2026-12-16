# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Is the start of the first triple of consecutive power residues uniformly bounded for odd exponents?

## Original statement

    For every odd integer $k\ge 3$, do there exist natural numbers $B$ and $N$, depending only on $k$, such that for every prime $p\ge N$ there is an integer $1\le r\le B$ for which $r,r+1,r+2$ are all nonzero $k$th power residues modulo $p$? Equivalently, is $\Lambda(k,3)<\infty$ for each such $k$?
    
    D. H. Lehmer, Emma Lehmer, W. H. Mills and J. L. Selfridge proved $\Lambda(3,3)=23532$ in 1962. Erdős Problems #436 records the question for odd $k\ge 5$ as open.

## Source or original work

    Paul Erdős and Ronald L. Graham, Old and new problems and results in combinatorial number theory (1980). Printed pp. 86–87 (PDF pp. 82–83), definition at the foot of p. 86 and the odd-exponent finiteness clause on p. 87.

## Definitions and assumptions

    Let $p$ be prime and let $k,m$ be positive integers. An integer $a$ is a nonzero $k$th power residue modulo $p$ if $a\not\equiv 0\pmod p$ and there is an integer $x$ such that $x^k\equiv a\pmod p$. Let $r(k,m,p)$ be the least positive start $r$ of a run $r,r+1,\ldots,r+m-1$ of such residues, with $r(k,m,p)=+\infty$ if there is no run. Write $\Lambda(k,m)=\limsup_{p\to\infty,\ p\ \mathrm{prime}}r(k,m,p)$.
