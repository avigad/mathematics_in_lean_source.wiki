Sets, Functions, and Relations
==============================

Types
-----

Done.


Sets
----

Done.


Functions
---------

Images and preimages. Some inclusions and identities.

More examples: maybe images and preimages with monotone functions (upper bounds, intervals, etc.)?

Using choice to define inverses.

Theorem: a function is injective if and only if it has a left inverse, and surjective if and only if it has a right inverse.

Corollary: there is a surjection from `α` to `β` if and only if there as an injection from `β` to `α`.

Example:
```
    variable α : Type*

    theorem Cantor : ∀ f : α → set α, ¬ surjective f :=
    begin
      intros f surjf,
      let S := { i | i ∉ f i},
      rcases surjf S with j,
      have h₁ : j ∉ f j,
      { intro h',
        have : j ∉ f j,
          { by rwa h at h' },
        contradiction },
      have h₂ : j ∈ S,
        from h₁,  -- make this a sorry
      have h₃ : j ∉ S,
        by rwa h at h₁,  -- make this a sorry
      contradiction
    end
```

(Make the justifications of `h₂` and `h₃` sorry.)



Using Sets and Functions
------------------------

Define the set of upper bounds on a set of reals and lower bounds. Show that the greatest lower bound of the set of upper bounds is the least upper bound.

Do the same calculation in a complete lattice.


Knaster-Tarski.


Relations
---------

Order relations.

Example: lexicographic order on a pair of partial orders is a partial order, and total if both are total.

Preorders. Example:
```
    import data.set.finite
    open set

    variables {α : Type*}

    def subset_star (s t : set α) : Prop := finite (t \ s)

    infix `⊆*`:50 := subset_star

    variables s t : set α

    #check s ⊆* t

    example : reflexive (λ s t : set α, s ⊆* t) :=
    by { intro s, rw [subset_star, set.diff_self], apply finite_empty }


    example : transitive (λ s t : set α, s ⊆* t) :=
    sorry
```

Equivalence relations. Example: show that if `x ≤ y` is a preorder, then `x ≤ y ∧ y ≤ x` is an equivalence relation.

Quotients. Show how to quotient a preorder to get a partial order with the right universal property.

Cantor-Bernstein
----------------

Do a complete proof. A straightforward way of doing it requires a recursive sequence of sets and a proof by induction, but we can show how to do that as we go.