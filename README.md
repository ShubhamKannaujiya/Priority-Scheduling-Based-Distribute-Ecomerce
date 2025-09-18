
# 🛒 Distributed E-Commerce System (Simulation)

This project simulates a **distributed e-commerce platform** where customer requests (orders) are processed by multiple **services** (e.g., Payment, Inventory, Shipping), each running multiple **worker threads** with limited resources. It demonstrates **concurrency, scheduling, synchronization, and performance evaluation** in an e-commerce-like environment.

---

## 🚀 Features

* Multiple **services** (e.g., Payment, Inventory, Logistics).
* Each service has multiple **worker threads** with different **priorities** and **resource capacities**.
* **Request lifecycle**:

  * ✅ **Accepted** → assigned to a worker thread if resources available.
  * ⏳ **Waiting** → queued until resources free up.
  * 🚫 **Blocked** → when all workers are busy.
  * ❌ **Rejected** → if request demands more resources than available capacity.
* Uses **mutex locks and threads** for concurrency control.
* Computes **waiting time, turnaround time, rejection count, and averages** for analysis.

---

## 🛠️ Technologies Used

* **C++11** (STL, chrono, threads)
* **POSIX Threads (pthreads)** for synchronization
* **Mutex Locks** for concurrency safety

---

## 📂 Project Structure

```
.
├── main.cpp   # Source code (distributed e-commerce simulation)
```

---

## ⚙️ System Workflow

1. **Initialization**

   * Number of services and worker threads are input.
   * Each thread is assigned a **priority** and **resource capacity**.

2. **Customer Requests (Orders)**

   * Each order has a **service type** (e.g., payment/inventory), **resource requirement**, and **arrival time**.

3. **Order Processing**

   * Scheduler assigns requests to available workers based on **priority and resources**.
   * If insufficient resources → request is **rejected**.
   * If all workers are busy → request is **blocked/waited**.

4. **Execution**

   * Worker threads simulate **order execution** (`sleep` used as processing delay).

5. **Metrics & Reports**

   * Compute **Waiting Time (WT), Turnaround Time (TAT), Average WT, Average TAT**.
   * Count **Rejected, Blocked, and Waited requests**.

---

## ▶️ Usage

### Compile

```bash
g++ -std=c++11 -pthread main.cpp -o ecommerce
```

### Run

```bash
./ecommerce
```

### Example Input

```
Enter the number of services: 2
Enter the number of threads per process: 2

Enter priority and resources for Service 0 and thread 0
1 5
Enter priority and resources for Service 0 and thread 1
2 3
Enter priority and resources for Service 1 and thread 0
1 4
Enter priority and resources for Service 1 and thread 1
2 6

Enter number of requests
5
Enter request type and resources.
0 3
1 2
0 5
1 6
0 7
```

---

## 📊 Example Output

```
id: 0 transactionType: 0 resources: 3 Request arrived
Service: 0 request resource: 3 assigned to thread: 0 available: 2
-----Service: 0 thread: 0 request: 0 started.-----
-----Service: 0 thread: 0 request: 0 completed.-----

id: 4 transactionType: 0 resources: 7 Request arrived
Service: 0 request id: 4 with resources: 7 is rejected.

Number of rejected requests: 1
id: 0 Waiting time: 0ms Turnaround time: 5000ms
id: 1 Waiting time: 0ms Turnaround time: 5000ms
Average Waiting Time: 0ms
Average Turnaround Time: 5000ms
```

---

## 🎯 Learning Outcomes

* Simulation of a **distributed e-commerce backend**.
* **Multi-threaded order processing** with concurrency control.
* **Scheduling and resource management** in a service-oriented system.
* **Performance evaluation** using real system metrics (WT, TAT, rejection/blocking stats).

---
