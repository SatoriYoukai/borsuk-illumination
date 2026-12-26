# Five directions for illuminating bodies of constant width in four dimensions

Siyuan Li

Let $K$ be a convex body of constant width one in Euclidean four-space.
If its squared circumradius $r$ satisfies $r\le 0.274$ or $r\ge 0.397$,
then the illumination number of $K$ is exactly five.

[Paper](main.pdf) · [LaTeX source](main.tex)

## Proof

For small radii a pair of contacts on the smallest enclosing ball
determines a plane and its orthogonal complement. Two directions
in the first plane and three obtained from an equilateral triangle
in the second one suffice. The estimates reduce to two rows of
rational endpoint comparisons.

For large radii any inclusion-minimal family of contacts whose
convex hull contains the centre has five members. The directions
from those five contacts towards the centre illuminate the body.
The proof selects a direction for each boundary point by comparing
the barycentric coordinates of that point with those of the centre.

Section 5 gives examples for every possible circumradius and explains
how to obtain a partition into at most five sets of smaller diameter.
The theorem does not address illumination for $0.274<r<0.397$
or resolve the general four-dimensional Borsuk problem.

## Build

The proof requires no computation or data files. To build the PDF,
run the following command in this directory.

~~~sh
tectonic main.tex
~~~

## Disclosure

Siyuan Li organized the research and set the goals and acceptance
criteria. Preliminary AI-assisted work in Google Antigravity
suggested the two choices of illuminating directions.
OpenAI Codex with GPT models developed the proofs presented here,
wrote the manuscript and conducted the internal reviews.
There has been no independent human verification. No priority
claim is made.
