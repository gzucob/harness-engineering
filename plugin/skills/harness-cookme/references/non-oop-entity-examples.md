# Non-OOP equivalents for "rich entity" / "no getter-setter"

Read this only when the OOP-paradigm gate (see
`default-architecture-template.md`) falls to the non-OOP branch — these
examples ground the reworded principle for stacks without an idiomatic
getter/setter vocabulary. Don't invent other language families beyond
these three; if the stack doesn't match any of them, apply the reworded
principle directly without forcing an example.

- **Go** — instead of exposing the field and letting callers mutate it
  directly (`order.Status = "cancelled"`), the method that applies the
  rule lives on the type itself: `func (o *Order) Cancel() error { ...
  validates the transition ... }`. An exported field where a validated
  transition should be is Go's version of the forbidden getter/setter.
- **Rust** — instead of `pub balance: f64` reachable from anywhere, expose
  `fn withdraw(&mut self, amount: f64) -> Result<(), Error>` that checks
  the invariant before mutating. Private field plus an invariant-enforcing
  method, not a getter/setter.
- **Functional/immutable (Elixir, Clojure, functional TS/JS)** — there's
  no object mutation, so the translation is "the transition function lives
  in the same module/namespace as the data." E.g. `Order.cancel(order)`
  returns a new `%Order{}` and lives inside the `Order` module, instead of
  some unrelated module pattern-matching and rebuilding the struct with
  `status: :cancelled` inline.
