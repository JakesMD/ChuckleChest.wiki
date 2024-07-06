```mermaid
block-beta
  columns 1
  block
    columns 1
    a["Database (Flight)"]
    b["Row-Level Security (Boarding gate)"]
    c["Authentication (Passport control)"]
  end
  space:1
  block
    d["ChuckleChest App"]
  end
  d-- "☁️ Cloud" -->c
```