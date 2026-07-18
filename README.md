# Patika Store Stock System

> **Status:** completed Java learning project. This is an in-memory console inventory exercise, not a production stock system or maintained package.

The application manages sample notebooks and phones, lets the user add or remove products, prints formatted inventory tables, and lists a fixed alphabetical brand catalog.

## What it demonstrates

- A shared `Product` base type with `Notebook` and `Phone` specializations.
- Brand objects referenced by products.
- In-memory collection creation, addition, deletion, and traversal.
- Console menus and formatted tabular output.
- Product-specific attributes including storage, RAM, display, battery, and color.

## Run it

Requires a JDK:

```bash
mkdir -p out
find src -name '*.java' -print0 | xargs -0 javac -d out
java -cp out Main
```

The application seeds fictional sample inventory on every run. Changes exist only for the lifetime of that process; there is no database or persistence layer.

## Structure

```text
src/Main.java              entry point
src/Store.java             menus, seeded inventory, and operations
src/product/Product.java   shared product model
src/product/Notebook.java  notebook-specific fields and formatting
src/product/Phone.java     phone-specific fields and formatting
src/product/Brand.java     brand identity
```

The repository intentionally has no deployment, release stream, or package publication. Its portfolio value is the small runnable object-model and collection exercise; later Java repositories demonstrate persistence, APIs, testing, and CI.
