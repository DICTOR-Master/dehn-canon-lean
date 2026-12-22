# Claims and the theorems that prove them

Each line: claim :: kind :: checked theorems :: why the theorems prove the claim itself and not only instances of it.
`dehnSet P` (study 2) is the Dehn invariant read from the set `P`: Σ over angle classes θ of (length of the points with
class θ) ⊗ θ, the class read from the cone of directions at the point as a sector area. `dehnLocal P` reads the same
sector angle from the cone of `P` near the point (`ltcone`: `x + t • v ∈ P` for every `t` in some interval `(0, ε]`),
round the line of translation directions of that cone (`invSpace`). `IsPoly P`: `P` is a bounded intersection of
finitely many closed half-spaces. Pieces of a dissection are convex polytopes moved by isometries, reflections included.

- Theorem 6′ (Hilbert's question in his words): two tetrahedra on one and the same base triangle, apexes at distance 1 from its plane, both volumes 1/6, neither scissors congruent nor equicomplementable :: impossibility :: hilbert_third_problem :: the pair is given by its corners; distances (Metric.infDist), volumes (Lebesgue measure of the convex hulls) and both negations are stated for the point sets, the negations for every dissection into convex polytopes and every isometry
- Theorem 6″ (the classical edge sum): for every convex polytope with interior points, `dehnSet P` is the sum over the edges of length ⊗ dihedral angle :: structure :: dehnSet_eq_edge_sum :: quantified over every `P` with `IsPoly P` and an interior point, in every 3-dimensional real inner product space; edges (exposed faces that are segments), facet normals and dihedral angles are defined from the set
- Theorem 4 (the bridge): scissors-congruent convex polytopes have the same invariant :: structure :: dehnSet_eq_of_scissorsCongruent :: quantified over all convex polytopes `P`, `Q` and every dissection into finitely many convex polytopes moved by isometries
- Corollary 4′ (finite unions): for a finite union of convex polytopes with disjoint interiors the sum of `dehnSet` over the pieces does not depend on the dissection and is kept by scissors congruence :: structure :: dehnSum_eq_of_scissors :: quantified over every family of pieces, every family of isometries and every two dissections of the two unions
- Theorem 6 (Dehn's theorem): no similar copy of the regular tetrahedron is scissors congruent to a similar copy of the cube :: impossibility :: similarTetra_not_scissorsCongruent_similarCube :: quantified over every scaling factor and every isometry on both sides
- Open question "Edge sums for solids that are not convex" (section 10): the invariant of a polyhedron that need not be convex, read from the set, is the sum over the pieces of any dissection into convex polytopes :: structure :: dehnLocal_iUnion :: quantified over every finite family of convex polytopes with pairwise disjoint interiors (any index type, any number of pieces, flat pieces allowed), in every 3-dimensional real inner product space; the left side is a function of the union as a set only
- The same question, the edge-sum form: the invariant of the union read from the set is the sum over the pieces of their edge sums Σ length ⊗ dihedral angle, the edges inside the solid and on its faces cancelling :: structure :: dehnLocal_iUnion_eq_edge_sum :: as above, for pieces with interior points; each piece's edges and angles are read from the piece as a set (dehnSet_eq_edge_sum)
- `dehnLocal` extends `dehnSet`: for every convex polytope the two readings are equal :: structure :: dehnLocal_eq_dehnSet :: quantified over every `P` with `IsPoly P`, flat ones included
- Scissors congruence keeps `dehnLocal` of finite unions of convex polytopes :: structure :: dehnLocal_eq_of_scissors :: quantified over every family of pieces with disjoint interiors and every family of isometries whose images have disjoint interiors

Controls in the library (not compared, so not listed above): the edge-sum form with the exterior angle π − dihedral
in place of the dihedral angle is false (`dehnLocal_ne_exterior_edge_sum`, the regular tetrahedron); the union form
without disjoint interiors is false (`dehnLocal_iUnion_ne_of_overlap`, the regular tetrahedron taken twice); the
theorem applies to a solid that is not convex (`tetraPair_not_convex`, `dehnLocal_tetraPair`: two regular tetrahedra
apart have invariant twice the tetrahedron's, not zero).

No solid in the paper's tables is non-convex: every solid of its tables (Tables 1 to 4; Table 5 lists the Lean studies) is an intersection of half-spaces (a convex
polytope), so the edge sum of Theorem 6″ applies to each directly.

Not formalised (one list, the same in README and formalization.yaml): Sydler's converse; that every 1-dimensional face
of a convex polytope is exposed (not needed); a formula for the edge sum of a solid that is not convex over a list of
the edges of the union itself (an edge of such a solid is not an exposed face, and the entry defines edges, `IsEdge`, as
exposed faces; the edge sum is stated as a sum over the pieces, with the invariant of the union read from the set).
