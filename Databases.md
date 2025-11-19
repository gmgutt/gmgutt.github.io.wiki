# Data

```mermaid
flowchart LR

peeps((person)) -- query --> db[(db)]
```

# Application

```mermaid
flowchart LR

peeps((person)) -- use --> a[application] -- query --> db[(db)]
```

# Multiple Applications

```mermaid
flowchart LR

peeps((person)) -- use --> a[application A] -- query --> db[(db)]
peeps -- use --> b[application B] -- query --> db

```

# Multiple People, Multiple Applications

```mermaid
flowchart LR

peeps((person 1)) -- use --> a[application A] -- query --> db[(db)]
peeps -- use --> b[application B] -- query --> db
p3((person x)) -- use --> b
p2((person a)) -- use --> b
p2 -- use --> c[application C] -- query --> db

```

# Data Sovereignty

```mermaid
flowchart LR

peeps((person 1)) -- use --> a[application A] -- query --> dba[(db)]
peeps -- use --> b[application B] -- query --> dbb[(db)]
p3((person x)) -- use --> b
p2((person a)) -- use --> b
p2 -- use --> c[application C] -- query --> dbc[(db)]

```