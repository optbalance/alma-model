---
targets: ["*"]
description: "Java class member order"
globs: ["**/*.java"]
---
# Java class member order

Every class follows this order, top to bottom. Never insert a field or method in the middle of
a class because it is convenient: find its section and put it there.

1. **Static fields:** logger first, then constants (strings, numbers, default configs, etc.).
2. **Object fields.**
3. **Static initialization blocks.**
4. **Constructors.**
5. **Static methods.**
6. **Object methods.**

## Submethods go right below their method

When a method is split into private submethods, put them directly below that method's body, in
the order it calls them. A submethod of a submethod goes below that submethod. This rule wins
over the section order: a private static submethod still sits below its caller.

A submethod called by several methods goes below the first of them, top to bottom in the file.

## Utility methods go to a util class

A helper that makes sense outside this class (date handling, parsing, conversion, formatting)
does not belong in it. Move it to a dedicated util class in a matching package: reuse an
existing one if it fits, otherwise create one. Do not keep a section of helpers at the bottom
of the class.

The test: a method that uses none of this class's fields, methods or types (only its
parameters, the JDK and libraries) is a utility method. A method that uses any of them is a
submethod and stays in the class.

A helper that works on one of the project's own types (for example `format(Order order)`)
belongs on that type as a method (`order.format()`), not in a util class.

## Test classes

In test classes, all helper methods go at the end of the class, after every test method. Do not
place them below the test that first uses them.

## Avoid nested types

Put classes, records, enums and interfaces in their own file in the same package. Nest a type
only when it must be hidden from the rest of the package, and say why in a comment. A nested
type goes at the end of the class.

## Example

```java
public class OrderService {
    private static final Logger LOG = LoggerFactory.getLogger(OrderService.class);
    private static final int MAX_ITEMS = 100;

    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    public static OrderService inMemory() { ... }

    public void place(Order order) {
        validate(order);
        save(order);
    }

    private void validate(Order order) { ... }   // submethod of place()

    private void save(Order order) {             // submethod of place(), also used by cancel()
        LOG.info("Saving order {}", DateUtils.toIso(order.createdAt()));   // util class
        ...
    }

    public void cancel(long id) {
        ...
        save(order);
    }
}
```

When you edit a class that is out of order, keep your change in order. Reorder the rest only
when asked.
