> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# FastPower.jl

A faster approximation of floating-point power, trading off some accuracy. Julia's built-in floating-point `^` aims for ~1ulp accuracy, while this floating-point power approximation gives far fewer accurate digits (approximately 10 digits) but is much faster. It is packaged as a library so opting in to replace `^` is easy, while the choice remains deliberate on the user's side.

## Installation

```julia
using Pkg
Pkg.add("FastPower")
```

## Using FastPower.jl

Using FastPower.jl is simple: instead of `x^y`, do this:

```julia
using FastPower
FastPower.fastpower(x,y)
```

That's it.

## FastPower vs FastMath (`@fastmath`)

The name follows Julia's convention of `x_fast` for approximate operations. FastPower is the `^_fast` or `pow_fast` function, following conventions developed in Base. However, it differs from Base's `pow_fast`, which is still much more accurate. `FastPower.fastpower` loses about 12 digits of accuracy on Float64, leaving about 3-4 digits of accuracy. For many applications, such as the adaptivity algorithm when solving differential equations, this can be enough accuracy for a power function approximation.

This approximation is tested for `x^y` where `x>=0` and `y>=0`. If `x<=1`, the approximation is accurate for very large values of `y`. If `x<100`, the approximation is accurate for `y<1`. If `x>100`, or if `x` is large and `y` is large, use caution.

## What about FastPow.jl?

These two packages are completely unrelated. [FastPow.jl](https://github.com/JuliaMath/FastPow.jl) is a specialization for *literal* integer powers: powers that are not only integers but appear as literal constants in the source code. It does things like:

```julia
x^5
```

which the `@fastpow` macro transforms into:

```julia
sq = x^2
fourth = sq^2
fourth * 2
```

This is faster than `^(::AbstractFloat, Integer)` but has a bit of accuracy loss compared to what LLVM generates by default for `x^5`.

FastPower.jl, meanwhile, is about floating-point powers (whose value may only be known at runtime).

## Why is this not in Base?

Maybe it could be. If you want to change `pow_fast` to this, open a PR. There can be debate about which one is better. As a separate package, though, there is no debate: use this one if lower accuracy and more speed are appropriate for your needs. Arguably, FastMath should be split from Base.

Also, one major purpose of this package is to allow the bithacking to live in a place that allows extensions enabling compatibility with automatic differentiation. Extensions for:

* Enzyme
* ForwardDiff
* Tracker
* ReverseDiff
* MonteCarloMeasurements
* Measurements

currently exist for this function. More can be added on-demand. This lets `pow_fast` be safe in most AD contexts, though in some cases improved extensions could be created to improve performance.

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
