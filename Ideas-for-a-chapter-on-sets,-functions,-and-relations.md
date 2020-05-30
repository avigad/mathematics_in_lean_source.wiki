Sets, Functions, and Relations
==============================

Sets, relations, and functions provide a uniform language for carrying out constructions in all the branches of the mathematics. Axiomatic set theory codifies that: since functions and relations can be defined in terms of sets, we get a formal foundation for mathematics.

Lean's foundation is based instead on the primitive notion of a *type* and functions between types. Then there is a derivative notion of set, but it is always a set of elements of some type.

This foundation can easily be interpreted in set-theoretic terms: a type is just a set. In that sense, the distinction between sets and types is artificial, but it many ways it is useful. For example, types are used to disambiguate notation and provide more informative error messages. In ordinary mathematics, when we deal with sets, they are usually subsets of some ambient domain: numbers, functions, points on the plane, and so on.

In this chapter, we'll show you how to formalize some set-theoretic concepts and constructions in Lean.


Types
-----

Basic types: `ℕ`, `ℤ`, `ℚ`, `ℝ`.

We have also seen that we can reason generically with variables ranging over types: `α`, `β`, `γ`.

Two important ways of building new types: `α → β`, `α × β`. We will show you more as they come up.

Predicates and relations are functions to `Prop`.

Example of how to define a new type:
```
    def gaussian_integer := ℤ × ℤ

    notation `ℤ[i]` := gaussian_integer

    namespace gaussian_integer

    variables x y z : ℤ[i]

    def zero : ℤ[i] := ⟨0, 0⟩
    def one : ℤ[i]  := ⟨1, 0⟩
    def ii : ℤ[i]   := ⟨0, 1⟩

    def add : ℤ[i] → ℤ[i] → ℤ[i] := λ ⟨a, b⟩ ⟨c, d⟩, ⟨a + c, b + d⟩
    def mul : ℤ[i] → ℤ[i] → ℤ[i] := λ ⟨a, b⟩ ⟨c, d⟩, ⟨a*c - b*d, a*d + b*c⟩
    def neg : ℤ[i] → ℤ[i]        := λ ⟨a, b⟩, ⟨-a, -b⟩

    instance : has_zero ℤ[i] := ⟨zero⟩
    instance : has_one  ℤ[i] := ⟨one⟩
    instance : has_add  ℤ[i] := ⟨add⟩
    instance : has_mul  ℤ[i] := ⟨mul⟩
    instance : has_neg  ℤ[i] := ⟨neg⟩

    #check (12345 : ℤ[i])
    #check x + 12345

    example : ii * ii = -1 := rfl

    end gaussian_integer
```

(Mention that you can type `ℤ[i]` as `\Z[i]` and the notation appears when you hit a space or tab after. Maybe also mention that close-brackets mechanism: you can just type over it rather than shifting past it.)

Prove a couple of simple theorems.

In the next chapter, we will show you how to establish more quickly that `ℤ[i]` is a commutative ring and declare that fact to Lean. At that point, you'll be able to use the `ring` tactic and all the calculation identities we have been using all along.

For another example of dealing with products, let's show that there is an injective function from `ℕ × ℕ` to `ℕ`.

```
    import data.nat.basic
    open function

    def f (x y : ℕ) := (x + y)^2 + x

    variables x y x' y' : ℕ

    theorem aux (h : f x y ≤ f x' y') : x + y ≤ x' + y' :=
    sorry

    def f' : ℕ × ℕ → ℕ := λ p, f p.1 p.2

    theorem inj_f' : injective f' := sorry
```

(Maybe leave it as an exercise, with lots of hints, for ambitious versions to define the Cantor pairing function and show that it is surjective as well.)


Sets
----

Basic operations, simple identities and inclusions. `ext`, `calc` with sets.

Under the hood: `set α` is defined to be `α → Prop`, `x ∈ s` is defined to be `s x`. In other words, sets are just predicates, with notation and operations that makes it easier to treat them as objects. This explains why `x ∈ s ∩ t` acts just like `x ∈ s ∧ x ∈ t`.

Set-builder notation. `{ y | p y }` unfolds to `(λ y, p y)`, so `x ∈ { y | p y }` unfolds to `p x`.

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
(Change the justifications of `h₂` and `h₃` to `sorry` and leave them as an exercise.)

Define the set of upper bounds on a set of reals and lower bounds. Show that the greatest lower bound of the set of upper bounds is the least upper bound.

Do the same calculation in a complete lattice.

Big unions and big intersections, and a couple of identities.


Functions
---------

Images and preimages. Some inclusions and identities.

More examples: maybe images and preimages with monotone functions (upper bounds, intervals, etc.)?

Using choice to define inverses.

Theorem: a function is injective if and only if it has a left inverse, and surjective if and only if it has a right inverse.

Corollary: there is a surjection from `α` to `β` if and only if there as an injection from `β` to `α`.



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