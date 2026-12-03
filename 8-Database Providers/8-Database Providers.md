**Republic of the Philippines**  
**Sorsogon State University**  
**COLLEGE OF INFORMATION COMMUNICATIONS TECHNOLOGY**  
Bulan Campus  
Zone 8, Bulan, Sorsogon  
Tel. No.: 056 311-0103; Email Address: cict@sorsu.edu.ph  

**Full Name:** Gelliana Margarette G. Natanauan  
**Date of Submission:** November 20, 2026  
**Programming & Section:** BSCS1-1  

---

# ASSIGNMENT: EXPLORING DATABASE PROVIDERS
**CC 101 - Introduction to Computing**

## Assignment Overview
In the lecture, you learned what a database and a Database Management System (DBMS) are, and that databases can be relational or NoSQL. In this assignment, you will research real database products used by companies, government offices, schools, and app developers. You will find out who provides each one, what type of database it is, and what kind of work it is best for.

### General Instructions
* This is an individual assignment.
* Write your answers in your own words. Copying text directly from a website without quotation marks and citation is plagiarism and will receive zero points for that part.
* Use credible sources such as the official website or documentation of each database product, and reputable technology publications. Wikipedia may help you find leads, but do not use it as one of your cited sources.
* Submit one file in PDF format.

---

## What You Will Do

### Part A. Choose Five Database Products
Choose five (5) database products to research. Your list must include:
* at least three (3) relational databases, and
* at least two (2) NoSQL databases.

You may choose from the list below or research other products not listed.

#### Table 1. Suggested database products
| Relational | NoSQL |
| :--- | :--- |
| MySQL | MongoDB |
| MariaDB | Firebase Cloud Firestore |
| PostgreSQL | Redis |
| Microsoft SQL Server | Apache Cassandra |
| Oracle Database | Neo4j |
| SQLite | Amazon DynamoDB |
| IBM Db2 | Apache CouchDB |

---

### Part B. Complete the Comparison Table
Make a table like the one below and fill it in for your five database products. Use these columns:
* **Database (Developer)** - the product name and the company or organization that develops it (e.g., MySQL (Oracle Corporation)).
* **Type** - relational or NoSQL. For NoSQL, also state the kind: document, key-value, wide-column, or graph.
* **License** - open-source, commercial (paid), or free with paid editions.
* **Best For** - the kind of system or work the database is most suitable for.

#### Table 2. Comparison table format (with example row)
| No. | Database (Developer) | Type | License | Best For |
| :---: | :--- | :--- | :--- | :--- |
| **Ex.** | Microsoft Access (Microsoft) | Relational, desktop | Commercial (part of Microsoft 365) | Small personal or office databases used on one computer or by a few users. |
| **1** | MySQL (Oracle Corporation) | Relational (RDBMS) | Open-source (with commercial editions available) | Web applications, content management systems (like WordPress), and dynamic e-commerce websites. |
| **2** | PostgreSQL (PostgreSQL Global Development Group) | Relational (Object-Relational) | Open-source (PostgreSQL License) | Complex data warehousing, enterprise-grade applications, and geographic information system (GIS). |
| **3** | MongoDB (MongoDB, Inc.) | NoSQL, Document store | Free with paid editions (Server Side Public License / Commercial) | Handling unstructured or semi-structured data, real-time analytics, and rapid agile software development. |
| **4** | SQLite (SQLite authors / Hwaci) | Relational (embedded) | Open-source / Public domain | Local desktop software, mobile apps, and embedded devices without a separate server. |
| **5** | Firebase Cloud Firestore (Google / Firebase) | NoSQL (document) | Free with paid editions (no-cost Spark tier and pay-as-you-go Blaze tier) | Serverless web and mobile apps needing real-time sync and offline support. |

---

### Part C. Write a Short Profile for Each Database
For each of your five database products, write a short profile using the headings below. Keep each item to one to three sentences.

#### 1. MySQL
* **Name and Developer:** MySQL is developed by Oracle Corporation, which provides both open-source and commercial releases (Oracle Corporation, n.d.-a).
* **Deployment:** It can be installed on local or cloud servers as a database server and is also used in embedded setups as well as managed cloud services (Oracle Corporation, n.d.-b; AltexSoft, 2023).
* **Real-World User:** Norwegian Cruise Line Holdings uses MySQL Enterprise Edition for shipboard operations where continuous availability and automatic traffic rerouting are essential (Oracle Corporation, n.d.-b).
* **One Strength:** MySQL pairs familiar SQL syntax and wide language compatibility with strong support for high-volume web and transaction workloads (Oracle Corporation, n.d.-b; AltexSoft, 2023).
* **One Limitation:** Scaling very large or rapidly growing datasets often requires careful database tuning and extra engineering effort compared with distributed systems (AltexSoft, 2023).

#### 2. PostgreSQL
* **Name and Developer:** PostgreSQL is developed and maintained by the PostgreSQL Global Development Group (PostgreSQL Global Development Group, n.d.-b).
* **Deployment:** It runs primarily on a client/server model deployed on-premises or on cloud servers, where a background server process manages data files and serves connected client applications (PostgreSQL Global Development Group, n.d.-a).
* **Real-World User:** Avito uses PostgreSQL across horizontally replicated nodes to serve more than 35 million monthly users and over 20 TB of classified advertisement data (PostgreSQL Wiki, 2026).
* **One Strength:** It handles demanding transactional and analytical workloads reliably with strong extensibility and rich indexing options (PostgreSQL Wiki, 2026).
* **One Limitation:** Setting up and tuning PostgreSQL for large-scale workloads can be complex for teams without experienced relational database administrators (Rathbone, 2023).

#### 3. MongoDB
* **Name and Developer:** MongoDB is developed by MongoDB, Inc., which offers Community Edition, Enterprise Advanced, and the managed MongoDB Atlas platform (MongoDB, Inc., n.d.).
* **Deployment:** It can be self-managed on-premises or run as a fully managed cloud service through MongoDB Atlas (MongoDB, Inc., 2025b).
* **Real-World User:** Victoria's Secret migrated e-commerce data onto MongoDB Atlas on Azure to support high daily transaction volume across billions of documents (MongoDB, Inc., 2025b).
* **One Strength:** Its flexible document model allows applications to evolve data fields naturally while supporting rich queries, search, and multi-document transactions (Amerman, 2025; MongoDB, Inc., 2025b).
* **One Limitation:** Modeling highly interconnected data requires shifting away from normalized table joins toward document-centric design, and heavy cross-collection joins are less natural than in relational tables (Amerman, 2025).

#### 4. SQLite
* **Name and Developer:** SQLite is created by its core authors and supported through Hwaci, with its code and documentation placed in the public domain (SQLite Consortium, 2026a).
* **Deployment:** SQLite is embedded directly inside the host application and reads and writes a single self-contained disk file or in-memory store without a separate database server (SQLite Consortium, 2025).
* **Real-World User:** Airbus uses SQLite in flight software for the A350 XWB family of aircraft alongside widespread use across desktop and mobile software (SQLite Consortium, 2026b).
* **One Strength:** It requires zero database server administration and stores an entire database in a single portable file that works reliably in offline or embedded environments (SQLite Consortium, 2025).
* **One Limitation:** Because it operates as an embedded library on local storage rather than a centralized multi-user server, it is not designed for heavy concurrent network writes across many remote clients (SQLite Consortium, 2025).

#### 5. Firebase Cloud Firestore
* **Name and Developer:** Firebase Cloud Firestore is a serverless NoSQL document database provided by Google through Firebase (Google Firebase, n.d.-a).
* **Deployment:** It is delivered exclusively as a managed cloud service accessed directly by web, mobile, and server SDKs without managing a database server (Google Firebase, n.d.-a).
* **Real-World User:** Galarm uses Firebase's managed infrastructure to serve millions of users across 175 countries while accelerating application development (Google Firebase, n.d.-a).
* **One Strength:** Cloud Firestore synchronizes document changes in real time across connected clients and supports offline reads and writes on mobile and web apps (Google Firebase, n.d.-a).
* **One Limitation:** Because billing scales with document reads, writes, deletes, storage, and network egress, high-volume or unoptimized query patterns can increase cloud usage costs (Google Firebase, n.d.-b; Google Firebase, n.d.-c).

---

### Part D. Recommend a Database
Read each situation below. Recommend one database product for each situation. It may be from your five or from Table 1. Explain your choice in three to five sentences, connecting your answer to the database's type and what it is best for.

#### 6. Campus Library Borrowing and Loan System
*Situation: A campus library needs a system to record books, borrowers, and loans. Several library staff will use it at the same time from different computers.*

**Recommendation:** I recommend PostgreSQL for the campus library system. Tracking books, borrower records, and loan transactions relies on structured relationships and strict data consistency so multiple staff computers do not accidentally double-book or lose loan status during simultaneous checkouts. As a relational database built for transactional reliability and multi-user client/server access, PostgreSQL keeps related tables organized and accurate across concurrent staff sessions (PostgreSQL Global Development Group, n.d.-a; PostgreSQL Wiki, 2026). Its open-source license also makes it practical for a campus environment without per-seat licensing barriers (PostgreSQL Global Development Group, n.d.-b).

#### 7. Real-Time Mobile Chat App with Varied Message Data
*Situation: A startup is building a mobile chat app. Messages must appear on thousands of users' phones in real time, and the data for each message can vary (text, photos, stickers).*

**Recommendation:** I recommend Firebase Cloud Firestore for the mobile chat startup. A chat app where messages vary between text, photos, and stickers benefits from Firestore's NoSQL document model, which stores flexible fields inside documents and subcollections without forcing every message into a rigid table layout (Google Firebase, n.d.-a; Google Firebase, n.d.-b). Firestore is purpose-built for mobile and web apps that need real-time synchronization across devices and offline support when a user's mobile signal drops. Running as a serverless cloud service also lets a small startup scale real-time updates without maintaining its own database servers.

#### 8. Offline Single-Laptop Sari-Sari Store Inventory Program
*Situation: A sari-sari store owner wants a simple inventory program on a single laptop. There is no internet connection and no separate server.*

**Recommendation:** I recommend SQLite for the sari-sari store inventory program. Because the store runs on a single laptop with no internet connection and no separate server, an embedded database engine fits naturally inside a local desktop application (SQLite Consortium, 2025). SQLite stores structured relational inventory tables in a single local file with zero server administration, making it reliable and easy to back up offline (SQLite Consortium, 2025). Its public-domain availability also allows the software to be used freely with no licensing overhead (SQLite Consortium, 2026a).

---

### Part E. List Your References

1. Amerman, S. (2025, February 10). *Busting the top myths about MongoDB vs relational databases*. MongoDB.
2. Google Firebase. (n.d.-a). *Cloud Firestore: Store and sync app data at global scale*.
3. MongoDB, Inc. (n.d.). *MongoDB licensing*.
4. Oracle Corporation. (n.d.-a). *Commercial license for OEMS, ISVs and VARs*. MySQL.
5. PostgreSQL Global Development Group. (n.d.-a). *PostgreSQL documentation: 1.2. Architectural fundamentals*.
6. PostgreSQL Wiki. (2026, May 18). *Performance case study*.
7. SQLite Consortium. (2026b). *Well-known users of SQLite*.

---

## Submission Details & Rubric

### Format and Submission Instructions
* Write your full name, program and section, and date of submission at the top of the first page.
* Use Century Gothic, 11 pt, on $8.5\times13$ in (long) paper with 1-inch margins.
* Organize your work using the headings Part B, Part C, Part D, and Part E.
* Save your file as `Lastname_Firstname_DatabaseProviders.pdf` (e.g., `Dela Cruz_Juan_DatabaseProviders.pdf`).

### Table 3. Grading Rubric
| Criteria | Description | Points |
| :--- | :--- | :---: |
| **Completeness** | Five database products are researched (at least three relational and two NoSQL). All columns in the comparison table and all five profile items are filled in. | 15 |
| **Accuracy** | The developer, type, license, and best use of each database are correct and match the cited sources. | 15 |
| **Recommendations** | Each of the three situations has a suitable database with a clear explanation linked to its type and best use. | 10 |
| **References** | At least five credible sources are listed in APA format. | 5 |
| **Format and Originality** | Follows the required format and headings, is written in the student's own words, and is free of copied text. | 5 |
| **Total** | | **50** |

*Note: Partial points are given for work that is incomplete or only partly correct in a criterion.*