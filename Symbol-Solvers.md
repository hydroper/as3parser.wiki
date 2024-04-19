A symbol solver that resolves references across the program is not available as part of this project.

If you wish to create one, consider defining the semantic model first.

# Arena

The arena holds a large list of strong references to symbols, which are all deallocated at once usually at the termination of the compiler.

```rust
use std::{cell::RefCell, rc::{Rc, Weak}};

pub struct Arena<T> {
    data: RefCell<Vec<Rc<T>>>,
}

impl<T> Arena<T> {
    pub fn new() -> Self {
        Self {
            data: RefCell::new(vec![]),
        }
    }

    pub fn allocate(&self, value: T) -> Weak<T> {
        let obj = Rc::new(value);
        self.data.borrow_mut().push(obj.clone());
        Rc::downgrade(&obj)
    }
}
```

The arena is used in a **symbol factory**.

# Symbol

The following is a mostly empty example of how to represent symbols:

```rust
use std::rc::{Rc, Weak};
use std::hash::Hash;
use std::ops::Deref;

/// An union data type that represents one of several symbols of the
/// ActionScript 3 language, such as classes, variable slots, virtual slots, methods, and values.
#[derive(Clone)]
pub struct Symbol(Weak<Symbol1>);

impl Eq for Symbol {}

impl PartialEq for Symbol {
    fn eq(&self, other: &Self) -> bool {
        self.0.ptr_eq(&other.0)
    }
}

impl Hash for Symbol {
    /// Performs hashing of the symbol by reference.
    fn hash<H: std::hash::Hasher>(&self, state: &mut H) {
        self.0.as_ptr().hash(state)
    }
}

macro_rules! access_symbol {
    ($symbol:expr) => { $symbol.0.upgrade().unwrap().as_ref() };
}

impl Symbol {
    pub fn is_variable_slot(&self) -> bool {
        matches!(access_symbol!(self), Symbol1::VariableSlot(_))
    }
}

impl ToString for Symbol {
    fn to_string(&self) -> String {
        match access_symbol!(self) {
            Symbol1::VariableSlot(_) => "a variable".into(),
            _ => "anything else".into(),
        }
    }
}

enum Symbol1 {
    Unresolved,
    VariableSlot(Rc<VariableSlot1>),
    MethodSlot(Rc<MethodSlot1>),
}

/// A variable slot.
/// 
/// # Supported methods
/// 
/// * `is_variable_slot()` — Returns `true`.
#[derive(Clone, Hash, PartialEq, Eq)]
pub struct VariableSlot(pub Symbol);

// Deref = delegates to "Symbol"
impl Deref for VariableSlot {
    type Target = Symbol;
    fn deref(&self) -> &Self::Target {
        assert!(self.0.is_variable_slot());
        &self.0
    }
}
```

# Attaching Symbols to Nodes

Attaching symbols to nodes is really simple.

[Documentation](https://github.com/hydroper/as3parser/blob/master/docs/attaching-meaning.md).

# Shared Containers

The `as3_parser::util` module defines the `SharedArray` and `SharedMap` structures, which are preferred over `Vec` and `HashMap` in most situations when defining the symbol structures.

It additionally includes `shared_array! []` and `shared_map! {}` macros.