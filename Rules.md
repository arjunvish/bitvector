# Formatting Rules for Rocq Proofs
1. The comment should correctly represent the logical formula that is being proven. It's statement should exactly match the theorem statement, including the direction of the equivalence, and other operators.
2. The comments should use a consistent language. For example, if != is used to represent not equals in one place, the same symbols should be used everywhere.
3. The white space between proofs and comments in InvCond.v and DepInvCond.v should be consistent.
4. Internal lemmas, unless they are anonymous and not too big should be defined in BVList.v 
5. Each theorem in InvCond and DepInvCond must correspond to an invertibility equivalence. 
6. Line lengths must be consistent through InvCond and DepInvCond.
7. The names of the lemmas should be consistent: bv<op_name>_<pred_name>. The left-to-right and right-to-left proofs should be internal to the equivalence proofs.
