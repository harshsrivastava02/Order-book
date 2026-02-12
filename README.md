# High-Performance Order Matching Engine (C++)

## Overview

This project implements a modular, thread-aware limit order book and matching engine in C++.  
It simulates core exchange behavior including order insertion, matching, cancellation, modification, and automatic expiration.

The engine follows a **price-time priority model** and supports multiple order types, making it a realistic representation of exchange-level matching logic.

---

## Key Features

- Limit Order Matching
- Market Orders (internally converted to GTC at best executable price)
- Fill and Kill (FAK)
- Fill or Kill (FOK)
- Good For Day (GFD) with automatic expiration
- Order Modification Support
- Trade Generation and Reporting
- Thread-safe order management
- Background pruning thread for GFD orders
- Level-wise quantity tracking
- FIFO execution within price levels

---

## Order Types Supported

### 1. Limit Orders
Inserted into the order book and matched based on price-time priority.

### 2. Market Orders
Converted internally to executable price limits based on current best bid/ask.

### 3. Fill and Kill (FAK)
Executes immediately against available liquidity.
Any unfilled portion is cancelled.

### 4. Fill or Kill (FOK)
Executes only if the full quantity can be matched.
Otherwise, the order is rejected.

### 5. Good For Day (GFD)
Remains active until market close (16:00).
Automatically cancelled by a background pruning thread.

---

## Matching Model

The engine implements strict:

- **Price Priority**
- **Time Priority (FIFO within each price level)**

### Matching Flow

1. Orders are inserted into bid or ask maps keyed by price.
2. The engine continuously matches:
   - Best bid vs best ask
3. If `bestBid >= bestAsk`, orders are matched.
4. Partial fills are handled correctly.
5. Filled orders are removed from:
   - Price level container
   - Global order lookup
6. Trade objects are generated and returned.

---

## Architecture

### Core Data Structures

- `std::map<Price, OrderPointers>` for:
  - Bids
  - Asks
- `std::unordered_map<OrderId, OrderEntry>` for fast order lookup
- Level-wise aggregate tracking using `data_`
- `std::list` for FIFO execution at each price level

---

## Thread Safety

- `std::mutex` protects order state
- `std::condition_variable` coordinates shutdown
- Background thread:
  - Periodically prunes Good For Day orders at 16:00

Clean shutdown is handled in destructor.

---

## Major Components

- `Orderbook` – Core matching engine
- `Order` – Represents individual orders
- `OrderModify` – Handles modification requests
- `Trade / TradeInfo` – Represents executed trades
- `LevelInfo` – Aggregated price level data
- `Side` / `OrderType` – Enumerations for order behavior

---

## Public API

### Add Order
```cpp
Trades AddOrder(OrderPointer order);
