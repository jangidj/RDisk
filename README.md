# Redis-Disk-Rust

A high-performance, low-memory, **Redis-compatible** server written in **Rust**, using **SQLite** for fully disk-based storage.

Redis-Disk-Rust implements a subset of the Redis (RESP) protocol while storing all data on disk, enabling datasets far larger than available RAM and ensuring persistent durability.

---

## 🚀 Key Features

* **Disk-Based Storage (SQLite + WAL)**
  Fully persistent, crash-safe storage without heavy RAM usage.

* **Low Memory Footprint**
  Ideal for large datasets or small servers.

* **High-Concurrency (Async I/O)**
  Powered by **Tokio** for efficient parallel connections.

* **Redis Protocol Compatible**
  Works with standard clients such as `redis-cli`.

* **Lightweight & Fast**
  Minimal overhead with an optimized Rust codebase.

---

## 📦 Supported Redis Commands

### **Strings**

* `GET key`
* `SET key value`
* `DEL key`

### **Hashes**

* `HGET key field`
* `HSET key field value`
* `HDEL key field`
* `HGETALL key`

### **Lists**

* `LPUSH key value`
* `RPUSH key value`
* `LPOP key`
* `RPOP key`

### **Sets**

* `SADD key member`
* `SREM key member`
* `SMEMBERS key`

### **Connection**

* `PING [message]`

---

## 🧪 Example Usage (via redis-cli)

```bash
redis-cli -p 6379

127.0.0.1:6379> PING
PONG

127.0.0.1:6379> SET mykey "Hello World"
OK

127.0.0.1:6379> GET mykey
"Hello World"
```

---

## 📝 License

MIT

---

If you want, I can generate:

* A **super-minimal 5-line README**
* A **more marketing-friendly release README**
* A **comparison table (Redis vs Redis-Disk-Rust)**
* A **project logo/banner**

Just tell me!
