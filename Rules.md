# Formatting Rules for Rocq Proofs
1. The comment should correctly represent the logical formula that is being proven. It's statement should exactly match the theorem statement, including the direction of the equivalence, and other operators.
2. The comments should use a consistent language. For example, if != is used to represent not equals in one place, the same symbols should be used everywhere.
3. The white space between proofs and comments in InvCond.v and DepInvCond.v should be consistent.
4. Internal lemmas, unless they are anonymous and not too big should be defined in BVList.v 
5. Each theorem in InvCond and DepInvCond must correspond to an invertibility equivalence. 
6. Line lengths must be consistent through InvCond and DepInvCond.

Theorem bv_ : forall (n : N), forall (s t : bitvector),
  (size s) = n -> (size t) = n -> iff
    ()
    (exists (x : bitvector), (size x) = n /\ ).
Proof.
Admitted.

(*  <=> (exists x, s ++ x  t) *)
Theorem bvconcat_ : forall (n_s n_t n_x: N), forall (s t : bitvector),
  size s = n_s -> size t = n_t -> iff
    ()
    (exists (x : bitvector), size x = n_x /\ ).
Proof.
Admitted.
