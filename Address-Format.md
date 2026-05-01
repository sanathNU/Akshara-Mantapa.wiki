
# Address Format

Akshara-Mantapa pages can be reached through an address. An address identifies exactly one page in the library, and the same address will always generate the same page.

The project supports two address forms:

- Raw hexadecimal address
- Hierarchical library address

## Raw Hex Address

The raw address is a large hexadecimal value.

It is the direct machine-readable form of a page location.

```text
93cebf0ea1c7096fe3de06fd119faec4c4d549bda55708577c...
```

Raw hex addresses are useful for precise storage, sharing, and internal computation.

## Hierarchical Address

For display and navigation, Akshara-Mantapa presents addresses in a Borges-inspired hierarchy:

```text
mandira.gode.patti.pustaka.puta
```

In English, this corresponds to:

```text
Room.Wall.Shelf.Book.Page
```

Example:

```text
24ea75265...849e4ebd.4.4.23.325
```

## Address Parts

### `mandira`

The `mandira` is the room identifier.

It represents the largest part of the address. For most addresses, this appears as a long hexadecimal value.

For smaller addresses, the room identifier may be displayed using Kannada grapheme clusters.

### `gode`

The `gode` is the wall number.

```text
Range: 1-4
```

Each room has 4 walls.

### `patti`

The `patti` is the shelf number.

```text
Range: 1-5
```

Each wall has 5 shelves.

### `pustaka`

The `pustaka` is the book number.

```text
Range: 1-32
```

Each shelf has 32 books.

### `puta`

The `puta` is the page number.

```text
Range: 1-410
```

Each book has 410 pages.

## Library Hierarchy

The full hierarchy is:

```text
Mandira
└── Gode
    └── Patti
        └── Pustaka
            └── Puta
```

Or in English:

```text
Room
└── Wall
    └── Shelf
        └── Book
            └── Page
```

## Structural Constants

```text
Walls per room   = 4
Shelves per wall = 5
Books per shelf  = 32
Pages per book   = 410
```

## Kannada Names

The hierarchy uses Kannada terms:

```text
mandira  = ಮಂದಿರ  = room
gode     = ಗೋಡೆ    = wall
patti    = ಪಟ್ಟಿ   = shelf
pustaka  = ಪುಸ್ತಕ = book
puta     = ಪುಟ     = page
```

These names are used to connect the address system to the literary and architectural metaphor of the library.

## When To Use Each Format

Use a raw hex address when:

- Storing an address programmatically
- Passing an address to low-level systems
- Preserving the exact internal representation

Use a hierarchical address when:

- Displaying an address to users
- Sharing a readable library location
- Navigating through the imagined structure of rooms, walls, shelves, books, and pages

## Notes

Both address formats refer to the same underlying page location.

A page reached through a raw hex address and the same page reached through its hierarchical address will produce identical content.
