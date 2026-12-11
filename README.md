# Web Application Security Labs

Hands-on practice finding common web application vulnerabilities using Burp Suite, PortSwigger Web Security Academy labs and Hacker101 CTF challenges.

## Goal

Learn how common web vulnerabilities work, how to find them, and how they can be prevented.

## What I Did

- Completed PortSwigger Web Security Academy labs on:
  - SQL injection
  - File path traversal
  - Access control vulnerabilities
- Used Burp Suite to intercept, inspect and modify HTTP requests and responses.
- Practised identifying vulnerabilities in authorized lab environments.
- Completed Hacker101 CTF challenges.

## Topics Covered

### SQL Injection

Inserting SQL into user input to change how the application queries its database. This can expose or change data the user should not have access to.

Prevention: parameterized queries, input validation, least-privilege database accounts.

### File Path Traversal

Using sequences like `../` in file paths to read files outside the folder the application intended.

Prevention: avoid passing user input to file system calls, validate and normalize paths, use an allow list of files.

### Access Control Vulnerabilities

Accessing pages, data or functions that should be restricted, for example by changing an ID in the URL or calling an admin function as a normal user.

Prevention: enforce access checks on the server for every request, deny by default.

## Tools Used

- Burp Suite
- PortSwigger Web Security Academy
- Hacker101 CTF

## Repository Contents

- report/ - Screenshots of successfully completing each lab and the approach used to solve it

## What I Learned

- How to use Burp Suite Proxy and Repeater to test web requests
- How these vulnerabilities look in real HTTP traffic
- Why server-side validation and access checks are needed
- How to think like an attacker to find weak points in an application

## Note

All testing was done only on intentionally vulnerable labs and CTF platforms made for practice. Do not test websites or applications without permission.
