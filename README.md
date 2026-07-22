## immudb:
`immudb` is an open-source, high-performance **immutable database** designed to provide **tamper-proof and cryptographically verifiable data storage**. It is developed by **Codenotary** and written in **Go**.

immudb হলো একটি open-source, high-performance, immutable (অপরিবর্তনযোগ্য) database যা মূলত tamper-proof data storage নিশ্চিত করার জন্য ডিজাইন করা হয়েছে।


immudb is database with built-in cryptographic proof and verification. It can track changes in sensitive data and the integrity of the history will be protected by the clients, without the need to trust the server.


immudb can operate as a key-value, relational (SQL) or document database, making it a truly no-SQL database. You can add new transactions, but deletion or modification of older transactions isn’t allowed, thus making your data immutable.



### Why Immudb?
immudb is a ledger database that has been developed with performance, scalability and versatility in mind. Our users love that they can store any kind of data (records, text, images, videos) in immudb. Great alternative to using a blockchain or ledger service.
 

#### Performance: 
- Lightweight and fast as a bullet to keep up with billions transaction every day.
- Process millions of transactions per second on high-end hardware.


#### Tamper Protection: 
- Data can only be added and never changed or deleted.
- You get a cryptographic verification of the integrity of your data at every transaction.
- Of course, our algorithms are FIPS-compliant.


#### Data Change History:
- Travel back in time and understand how your data has changed.
- Create data change reports for your auditors and compliance officers.
- Best of all - it's GDPR compliant.


#### Resilience:
- Uptime for months on end.
- High availability with synchronous or asynchronous replication.


#### Flexibility:
- Insert data using SQL or K/V.
- Connect with JDBC, ODBC and SDKs for all popular languages. Compatible with pgAudit to please your auditors and compliance officers.


#### Multi-platform:
- Run it in the cloud or on-premises, embedded or standalone.
- Microsoft Windows, Linux, FreeBSD, z/OS, macOS.



### Use Cases:

- **DevOps Security** – Integrate with Jenkins to verify code integrity and secure CI/CD pipelines.
- **File Integrity** – Protect sensitive files such as financial records, invoices, contracts, educational transcripts, and other critical documents from tampering.
- **Document Verification** – Ensure the authenticity and integrity of legal documents, emails, forms, and downloaded files.
- **IoT Data Protection** – Secure IoT sensor data with immutable storage to prevent data loss or unauthorized modifications.
- **Financial Services** – Safeguard investment guidelines, stock market data, and financial portfolios with tamper-proof records.
- **Compliance & Audit Logging** – Store application and system logs immutably to meet regulatory requirements such as PCI DSS.
- **Healthcare** – Protect medical records, laboratory test results, and pharmaceutical formulas from unauthorized changes.
- **Transaction Security** – Secure credit card transactions, digital certificates, checksums, and other critical security data with cryptographic verification.



### Traditional DB vs immudb:

| Feature       | MySQL/PostgreSQL    | immudb                 |
| ------------- | ------------------- | ---------------------- |
| Update/Delete | Yes                 | No (logical immutable) |
| Tamper-proof  | No                  | Yes                    |
| Audit trail   | Limited or external | Yes, built-in          |
| Cryptographic Verification | No     | Yes                    | 
| Historical Data Integrity | Limited | Guaranteed            |
| Speed         | high                | high                   |
| Use case      | general apps        | secure logs/audit      |



**In short**: `immudb` is best suited for any application that requires immutable storage, tamper detection, cryptographic verification, and reliable audit trails for sensitive or mission-critical data.




---
---


### Ref: 
- [immudb Docs](https://docs.immudb.io/master/immudb)
- [github.com | codenotary/immudb](https://github.com/codenotary/immudb)


