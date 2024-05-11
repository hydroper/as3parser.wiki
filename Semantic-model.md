A symbol solver that resolves references across the program is not available as part of this project.

If you wish to create one, consider defining the semantic model first.

# Modeling the Semantics

Define symbols for a semantic model with the help of the [SModel](https://lib.rs/crates/smodel) crate, which provides an arena-oriented inheritance symbol declaration with dynamic dispatch for Rust.

# Attaching Semantics to Nodes

Attaching symbols to nodes is really simple.

[Mapping nodes to semantics](https://github.com/hydroper/as3parser/wiki/Mapping-nodes-to-semantics)