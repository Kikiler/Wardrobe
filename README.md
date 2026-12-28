# Kitbox — Cabinet Management Application

A digitalization project for **Kitbox**, a company selling customizable cabinets in kit form. This application enables customers and store sellers to configure and encode cabinet orders in-store, validate part compatibility, manage stock, and handle invoicing.

> **Contributing:** Please read [contribute.md](./contribute.md) before making any changes.

## Project Overview

Previously, customers filled out paper order forms from a catalogue, leading to compatibility errors and part-picking mistakes. This application streamlines the entire workflow from order configuration to stock management.

### Order Composition
- **Cabinet Configuration:** Assemble up to **7 lockers** per cabinet, held together by **4 angle irons** (cut to match the total height of the lockers; each locker height equals its vertical battens plus `2 × 2 cm` for the crossbars).
- **Locker Specifications:**
  - Dimensions (height, width, depth)
  - Panel color (uniform across all panels in a locker)
  - Optional doors (with cup handles, except for glass doors) and customizable door/angle iron colors
  - Compatibility validation (e.g., door width constraints)
- **Locker Components:** 4 vertical battens, 2 front crossbars (2 grooves for doors), 2 back crossbars (1 groove for panel), 4 side crossbars (1 groove for panel), 2 horizontal panels, 2 side panels, 1 back panel, and optional 2 doors with 2 cup handles.
- **Order & Payment Flow:**
  - If all parts are in stock, the order can be fulfilled immediately.
  - If any parts are unavailable, the customer pays a deposit and returns when the order is ready.
  - Customers pay upon receipt of parts and receive an invoice.

### Stock Management
- **Part-Level Inventory:** Stock is tracked by individual parts rather than pre-assembled lockers, as parts can be reused across different locker configurations.
- **Multi-Supplier Support:** Each part can be supplied by multiple suppliers.
- **Supplier Selection:** Automatically selects the supplier offering the **best price**, or the **best delivery time** if prices are identical.
- **Minimum Stock:** Calculated based on historical part sales.
- **Catalogue Updates:** Supplier prices can be regularly updated from supplier catalogues.

### Extensibility
- The architecture is designed so new elements (such as shelves and drawers) can be added without modifying existing working features.

## Tech Stack & Architecture

- **Language:** C#
- **Database:** MySQL / MariaDB
- **Architecture:** Follows **SOLID** principles (Single Responsibility, Open/Closed) and avoids code duplication.
- **Language Standard:** All code, user interfaces, and documentation are in English.
