# 2.4.1, page 19

> Suppose that _P_ is a predicate on the natural numbers. Then:  
> * If _P_(0)
> * and, for all _i_, _P_(_i_) implies _P_(_i_ + 1),
> * then _P_(_n_) holds for all _n_.

* [@tomstuart](https://github.com/tomstuart): A simple example is to take _P_(_n_) as “_n_ is not negative”. More formally, _P_(_n_) is “0 ≤ _n_”.
  * _P_(0) is “0 ≤ 0”. We want to show that 0 ≤ 0 is true.
    * This is a thing we can directly check.
    * 0 ≤ 0 is immediately true from the definition of ≤
    * more formally: the tuple (0, 0) is an element of the relation ≤
    * So _P_(0) is true.
  * If we assume _P_(_i_), then 0 ≤ _i_. We want to use 0 ≤ _i_ to show that 0 ≤ _i_ + 1.
    * We can’t directly check this, because we don’t know the value of _i_ — it could be any natural number.
    * From the definition of ≤ we know that _i_ ≤ _i_ + 1 is true
    * We also know that ≤ is a transitive relation
        * transitive relation: “if _a_ ≤ _b_ and _b_ ≤ _c_ then _a_ ≤ _c_”
    * So if 0 ≤ _i_ and _i_ ≤ _i_ + 1, then 0 ≤ _i_ + 1
    * which is what we wanted to prove
    * So _P_(_i_) implies _P_(_i_ + 1).
  * We have shown both that _P_(0) is true and that _P_(_i_) implies _P_(_i_ + 1) regardless of the value of _i_, so we’ve proved that _P_(_n_) is true for all _n_, i.e. all natural numbers are not negative.
