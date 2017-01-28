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

* [@tomstuart](https://github.com/tomstuart): A more complex example is to take _P_(_n_) as “the sum of all the natural numbers up to and including _n_ is equal to _n_(_n_ + 1) / 2”.
  * _P_(0) is “the sum of all the natural numbers up to and including 0 is equal to 0(0 + 1) / 2”. We want to show that this statement is true.
    * This is a thing we can directly check.
    * “all the natural numbers up to and including 0” is just 0, so the sum of “all” of them is also 0.
    * 0(0 + 1) / 2 = 0 / 2 = 0.
    * So “the sum of all the natural numbers up to and including 0” and “0(0 + 1) / 2” are both zero, and therefore equal
    * So _P_(0) is true.
  * If we assume _P_(_i_), then 0 + … + _i_ is equal to _i_(_i_ + 1) / 2. We want to use that to show that _P_(_i_ + 1) is true, namely: 0 + … + _i_ + (_i_ + 1) is equal to (_i_ + 1)(_i_ + 2) / 2.
    * We can’t directly check this, because we don’t know the value of _i_ — it could be any natural number.
    * From _P_(_i_) we know that 0 + … + _i_ + (_i_ + 1) = _i_(_i_ + 1) / 2 + (_i_ + 1)
      * because _P_(_i_) says that 0 + … + _i_ = _i_(_i_ + 1) / 2, and we can just add (_i_ + 1) to both sides
    * Then we can do some algebra:
      * factor out _i_ + 1: _i_(_i_ + 1) / 2 + (_i_ + 1) = (_i_ + 1)(_i_ / 2 + 1)
      * introduce common denominator: (_i_ + 1)(_i_ / 2 + 1) = (_i_ + 1)((_i_ + 2) / 2)
      * remember that division by 2 is multiplication by 1/2
      * use associativity of multiplication by 1/2: (_i_ + 1)((_i_ + 2) / 2) = (_i_ + 1)(_i_ + 2) / 2
    * So 0 + … + _i_ + (_i_ + 1) really is equal to (_i_ + 1)(_i_ + 2) / 2
    * So _P_(_i_) implies _P_(_i_ + 1).
  * We have shown both that _P_(0) is true and that _P_(_i_) implies _P_(_i_ + 1) regardless of the value of _i_, so we’ve proved that _P_(_n_) is true for all _n_, i.e. the sum of all the natural numbers up to and including _n_ is equal to _n_(_n_ + 1) / 2 for every natural number _n_.
