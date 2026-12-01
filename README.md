# Active_Directory
This is a windows security activity, what happened, what I discovered and findings I documented 



 **Day 55 — LDAP Assessment Report**

Final task: Documentation and assessment

## **1. Assessment objective**

Determine whether the LDAP service on our Active Directory Domain Controller is reachable and whether directory information can be retrieved using anonymous or authenticated LDAP queries.

## **2. Target information**

| Item               | Value                 |
| ------------------ | --------------------- |
| Target             | DC01                  |
| Domain             | `ad.corp.test`        |
| IP address         | `192.168.100.10`      |
| Assessment machine | Kali Linux (ATTACK01) |
| LDAP               | TCP 389               |
| LDAPS              | TCP 636               |

## **3. Tests performed and results**

| Test                      | Result           | Evidence                                      |
| ------------------------- | ---------------- | --------------------------------------------- |
| LDAP connectivity         | Passed           | Port 389 reachable                            |
| Anonymous LDAP search     | Failed           | `Operations error` — successful bind required |
| Authenticated simple bind | Failed           | Stronger authentication required              |
| LDAPS connectivity        | Partially passed | TCP port 636 open                             |
| TLS handshake             | Failed           | No peer certificate received                  |
| Certificate inspection    | Checked          | Personal certificate store appeared empty     |
| User enumeration          | Not completed    | No user list retrieved                        |
| Group enumeration         | Not completed    | No group membership data retrieved            |

## **4. Evidence collected**

### **Evidence A — Anonymous LDAP search**

The Domain Controller returned:

```
result: 1 Operations error

In order to perform this operation
a successful bind must be completed on the connection.
```

**Interpretation:** Anonymous access was insufficient for the user search we attempted.

### **Evidence B — Authenticated LDAP bind**

The server returned:

```
ldap_bind: Strong(er) authentication required (8)

The server requires binds to turn on integrity checking
if SSL\TLS are not already active on the connection.
```

**Interpretation:** DC01 requires additional authentication/connection protection for this bind method.

### **Evidence C — LDAPS TLS handshake**

Our TLS test returned:

```
CONNECTED
write:errno=104
no peer certificate available
SSL handshake has read 0 bytes
```

**Interpretation:** TCP connectivity to port 636 was established, but the TLS handshake did not complete successfully. LDAPS communication was not established.

## **5. Security findings**

Finding 1 — LDAP authentication protection enforced

DC01 rejected the simple LDAP bind we attempted because the connection did not meet its security requirements.

Assessment: A protective control was observed. No bypass was demonstrated.

Finding 2 — LDAPS connectivity issue

TCP port 636 was reachable, but TLS negotiation failed and no server certificate was received during our test.

Assessment: LDAPS functionality could not be verified. Further investigation is required.

## **6. What we did not establish**

This is equally important in professional reporting.

- We did not successfully retrieve a domain user list.
- We did not enumerate security groups through LDAP.
- We did not determine users' actual privileges through LDAP.
- We did not confirm whether authenticated LDAP queries would succeed using a properly protected connection.
- We did not establish that LDAPS is fully configured or operational.

We must not claim these findings without evidence.

## **7. Recommended remediation and investigation**

For the Domain Controller administrator:

1. Review LDAP signing requirements and LDAP channel binding configuration.
2. Investigate the LDAPS listener and certificate configuration.
3. Ensure DC01 has a suitable certificate issued by an appropriate CA, with the correct server identity and certificate purposes.
4. Verify LDAPS with a proper TLS handshake after configuration.
5. Maintain LDAP security protections rather than disabling them to accommodate insecure clients.

## **8. What you learned on Day 55**

## **Day 55 — Knowledge gained**

- LDAP is a protocol used to communicate with directory services.
- Active Directory stores objects such as users, groups, and computers.
- Objects contain attributes.
- LDAP can be used to retrieve directory information.
- Enumeration is the process of systematically discovering information.
- LDAP Bind is related to authentication.
- A successful TCP connection does not guarantee a successful LDAP operation.
- Authentication and authorization are different.
- LDAP security controls can prevent certain queries.
- Findings must be based on evidence, not assumptions.
