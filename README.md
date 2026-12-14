# Databricks Unity Catalog Group Based Access Governance

A hands-on lab showing how to govern access to data in **Databricks Unity Catalog** the right way: **access goes to groups, never to individual people.** Three teams get three different levels of access to the same table, a sensitive column is masked, and removing someone from a group removes their access right away.

> **Result:** contractors blocked completely · analysts read-only with emails hidden · engineers read and write with full data · a leaver loses access the moment they leave the group. **All tested, including the denials.**

---

## The problem

As data platforms grow, access often gets granted one person at a time. Over months that turns into a tangled permissions model nobody can explain or audit, and people keep access long after they need it.

The fix is a simple rule: **people join groups, and groups get permissions.** Then access reviews come down to "who's in which group," and offboarding is one change.

## Access model

| Group | Who | Catalog / Schema | Table `orders` | `email` column |
|---|---|---|---|---|
| `data_engineers` | Builds and maintains data | ✅ use | ✅ read and write (inherited from schema) | ✅ real values |
| `data_analysts` | Reports on data | ✅ use | ✅ read only | 🔒 masked |
| `contractors` | External, no data need | ❌ none | ❌ none | ❌ none |

```mermaid
flowchart LR
    U1[Engineer] --> G1[data_engineers]
    U2[Analyst] --> G2[data_analysts]
    U3[Contractor] --> G3[contractors]
    G1 -->|USE, SELECT, MODIFY on schema| S[(lab_inventory.sales)]
    G2 -->|USE + SELECT on table only| T[orders table]
    G3 -.->|no grants| X[Blocked at catalog]
    S --> T
    T --> M{email column mask}
    M -->|data_engineers| E[real email]
    M -->|everyone else| H["*** hidden ***"]
```

## Two layers of access in Databricks

| Layer | Controls | Where |
|---|---|---|
| **Entitlements** | What a person can *sign in to and use* (workspace, SQL editor) | Settings → Identity and access |
| **Data permissions** | What *data* they can see or change | `GRANT` statements in Unity Catalog |

All three groups can sign in and run queries. **What they can reach is decided only by data permissions.** That's why the contractor can open the SQL editor but still sees nothing. Admin access was turned **off** for every group.

## Tech used

- Databricks Free Edition: Unity Catalog, Serverless SQL Warehouse, SQL Editor
- Account-level groups (the same kind Okta SCIM would sync in production)
- Unity Catalog privileges: `USE CATALOG`, `USE SCHEMA`, `SELECT`, `MODIFY`, `CREATE TABLE`
- Column masking with a SQL function and `is_account_group_member()`

---

## Lab build, step by step

### 1. Create the data

```sql
CREATE CATALOG IF NOT EXISTS lab_inventory;
CREATE SCHEMA IF NOT EXISTS lab_inventory.sales;

CREATE TABLE lab_inventory.sales.orders (
  order_id INT, customer STRING, email STRING, amount DECIMAL(10,2), region STRING
);
INSERT INTO lab_inventory.sales.orders VALUES
  (1,'Acme Corp','buyer@acme.com',1200.00,'East'),
  (2,'Globex','ap@globex.com',850.50,'West'),
  (3,'Initech','orders@initech.com',430.00,'East');
```

<img width="1575" height="799" alt="Screenshot 2026-12-14 at 14 03 45" src="https://github.com/user-attachments/assets/02d21679-d7da-4199-9d95-0d56a20d0359" />

The new table appears in Catalog Explorer under `lab_inventory → sales → orders`:

<img width="1568" height="838" alt="Screenshot 2026-12-14 at 14 05 12" src="https://github.com/user-attachments/assets/3e357460-7b72-4e66-9b88-9973f6e7d960" />

### 2. Create groups and users

Settings → Identity and access → **Groups**:

<img width="1121" height="610" alt="Screenshot 2026-12-14 at 14 13 30" src="https://github.com/user-attachments/assets/de4a3e62-08e4-419e-bf5b-e2cf5409732b" />

Three **account-level** groups were created (Source: *Account*). These are the same kind of groups an identity provider like Okta pushes through SCIM.

One test user was added for each group:

<img width="1372" height="569" alt="Screenshot 2026-12-14 at 14 44 43" src="https://github.com/user-attachments/assets/90dfe251-595f-4f6d-a30f-cfb1476c3946" />

### 3. Grant access to groups only

```sql
-- Analysts: read only, on one table
GRANT USE CATALOG ON CATALOG lab_inventory TO `data_analysts`;
GRANT USE SCHEMA  ON SCHEMA  lab_inventory.sales TO `data_analysts`;
GRANT SELECT      ON TABLE   lab_inventory.sales.orders TO `data_analysts`;

-- Engineers: read and write, on the whole schema
GRANT USE CATALOG ON CATALOG lab_inventory TO `data_engineers`;
GRANT USE SCHEMA, SELECT, MODIFY, CREATE TABLE ON SCHEMA lab_inventory.sales TO `data_engineers`;

-- Contractors: nothing on purpose

-- Access review
SHOW GRANTS ON TABLE lab_inventory.sales.orders;
```

<img width="1219" height="767" alt="Screenshot 2026-12-14 at 14 48 13" src="https://github.com/user-attachments/assets/d6367c61-8b4b-4147-b168-0cad767cea7a" />

The review shows two things:
- **Every row is a group, never a person.**
- **Inheritance:** engineers' grants show `ObjectType = SCHEMA`, so they apply to every table in `sales`, including future ones. Analysts were granted on **one table only**, which is the tighter scope.

### 4. Test every case, including the denials

Each test was run by signing in as that user in a separate private browser window.

**Analyst can read**, which returns the 3 rows:

<img width="1526" height="738" alt="Screenshot 2026-12-14 at 14 50 01" src="https://github.com/user-attachments/assets/215dac29-eaed-4c1f-b9f6-1b4a2dee54ff" />

**Analyst can't write:**
> `PERMISSION_DENIED: Principal '<analyst>' does not have INSERT on Table 'lab_inventory.sales.orders'.`

<img width="1577" height="693" alt="Screenshot 2026-12-14 at 14 51 14" src="https://github.com/user-attachments/assets/d9cdfa25-96e1-4797-a641-778831c21217" />

**Contractor is blocked at the very first level, the catalog.** They can't even see that the schema or table exist:
> `[INSUFFICIENT_PERMISSIONS] Principal '<contractor>' does not have USE CATALOG on Catalog 'lab_inventory'.`

<img width="1567" height="723" alt="Screenshot 2026-12-14 at 15 05 26" src="https://github.com/user-attachments/assets/afd6295e-6357-4a09-b475-6f232236f34c" />

Note the built-in **Request permissions** button. Access is requested and approved, never standing by default.

**Engineer can write.** The INSERT succeeds:

<img width="1573" height="732" alt="Screenshot 2026-12-14 at 15 10 30" src="https://github.com/user-attachments/assets/0c773698-3e2d-4e4f-8165-9ca12f760de8" />

**Engineer can read**, and the new row shows up:

<img width="1576" height="740" alt="Screenshot 2026-12-14 at 15 11 58" src="https://github.com/user-attachments/assets/94b844d5-7801-471a-9b0b-51f0abfb3f3a" />

| User | Read | Write | Where they were stopped |
|---|---|---|---|
| Contractor | ❌ | ❌ | Catalog: no entry at all |
| Analyst | ✅ | ❌ | Table: read-only |
| Engineer | ✅ | ✅ | Not stopped |

### 5. Mask a sensitive column

Customer emails are personal data, so only engineers should see them. A column mask enforces that **inside the table itself**, so it applies to every query, tool, and dashboard.

```sql
CREATE OR REPLACE FUNCTION lab_inventory.sales.mask_email(email STRING)
RETURN CASE WHEN is_account_group_member('data_engineers') THEN email
            ELSE '*** hidden ***' END;

ALTER TABLE lab_inventory.sales.orders
  ALTER COLUMN email SET MASK lab_inventory.sales.mask_email;
```

<img width="1233" height="672" alt="Screenshot 2026-12-14 at 15 15 19" src="https://github.com/user-attachments/assets/b75a09fd-3628-4f2b-ae3c-5ceaaa71d1d3" />

**Even the admin sees hidden values**, because the admin isn't in `data_engineers`. Seeing sensitive data depends on group membership, not on being an administrator:

<img width="1575" height="781" alt="Screenshot 2026-12-14 at 15 15 45" src="https://github.com/user-attachments/assets/39db086b-e29f-4f31-9ddf-97d7cd9010c4" />

**Engineer sees real emails:**

<img width="1579" height="757" alt="Screenshot 2026-12-14 at 15 17 03" src="https://github.com/user-attachments/assets/b889c8f9-6af0-4e5f-afac-001ab153e49a" />

**Analyst can still read the table, but emails are hidden:**

<img width="1565" height="825" alt="Screenshot 2026-12-14 at 15 22 43" src="https://github.com/user-attachments/assets/5a42f10a-3098-47e9-8919-c870e55f4133" />

### 6. Leaver test: remove the user from the group

The analyst was removed from `data_analysts`. No individual grants needed cleanup, because there never were any.

<img width="1565" height="825" alt="Screenshot 2026-12-14 at 15 22 43" src="https://github.com/user-attachments/assets/5b07fc8f-9247-4bfa-9c9c-02713199f84e" />

Their next query was **denied immediately**, at the catalog, just like a contractor:

<img width="1576" height="571" alt="Screenshot 2026-12-14 at 15 25 28" src="https://github.com/user-attachments/assets/c8c2c6da-b514-4538-8987-07308b290d57" />

<img width="1579" height="785" alt="Screenshot 2026-12-14 at 15 29 06" src="https://github.com/user-attachments/assets/2c0c79a1-b76b-4f84-8163-7745e852a4fa" />

---

## What this lab proves

- **Group-based access only.** No grants to individual people, so access reviews come down to group membership.
- **Least privilege by layer.** Catalog → schema → table → column, each opened only as far as needed.
- **Denials are tested, not assumed.** Every "should fail" case was run and captured.
- **Sensitive data is protected inside the table**, not by trusting each tool or user.
- **Offboarding is one change.** Remove the user from the group and access is gone.

## How I'd do it in production

This lab used manually created groups. In a real company I would:

- **Sync groups from Okta with SCIM** at the Databricks account level, so joiners, movers, and leavers flow automatically from HR to Okta to Databricks. I built the same pattern for Snowflake in a separate project. Account-level SCIM wasn't available on the free plan, so it isn't part of this lab.
- **Manage grants as code** (for example, the Terraform Databricks provider) so every permission change is reviewed and tracked in Git.
- **Watch audit logs** (Databricks system tables) for denied queries and unusual access.
- **Run quarterly access reviews** with data owners using `SHOW GRANTS` and group membership exports.
- **Use row filters** where teams should only see their own region or business unit.


## Security notes

- All data is fake sample data in a Databricks Free Edition workspace.
- Test user emails and workspace IDs are blurred in the screenshots.
- No tokens, passwords, or secrets are stored in this repo.
