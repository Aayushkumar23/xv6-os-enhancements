# 📘 xv6 Operating System Projects

This repository contains a collection of implementations and experiments based on the **xv6 operating system**.

---

## 📌 Overview

The project focuses on exploring and implementing core operating system concepts within the xv6 environment, including:

* System calls
* Process management
* Scheduling algorithms
* Synchronization mechanisms

Each module demonstrates practical understanding through implementation and testing.

---

## 🧪 Implementations

### 🔹 User Programs & System Calls

* Developed user-level programs using system calls such as:

  * `getpid()`
  * `fork()`
  * `pipe()`

* Extended system functionality by implementing:

  * `getppid()`
  * `waitpid()`
  * Custom process creation mechanisms
  * Process-related utilities

---

### 🔹 Scheduling Algorithms

Implemented and analyzed multiple CPU scheduling techniques:

* First Come First Serve (FCFS)
* Shortest Job First (SJF)
* Round Robin (RR)
* UNIX-style scheduler

Performance comparisons were conducted using relevant metrics.

---

### 🔹 Synchronization

Implemented synchronization primitives and applied them to classic problems:

* Condition Variables
* Semaphores

Use cases:

* Barrier synchronization problem
* Multiple Producer–Multiple Consumer bounded buffer problem

---

## ⚙️ Project Structure

* `Assignments/` → Contains implementation details and descriptions


---

## 🎯 Purpose

This project demonstrates:

* Understanding of operating system internals
* Implementation of scheduling and process control
* Handling concurrency using synchronization techniques
* Hands-on experience with system-level programming

---

## ⚠️ Note

* The base xv6 code is a standard educational OS used for learning purposes
* This repository focuses on modifications and added implementations

---

## 📌 Summary

A comprehensive exploration of operating system concepts through practical implementation in the xv6 environment.
