
PK - Primary Key
FK - Foreign Key

companies(id PK, name)

warehouses(id PK, company_id FK, name, location)

products(id PK, company_id FK, name, sku UNIQUE, price, is_bundle)

inventory(product_id FK, warehouse_id FK, quantity,
          UNIQUE(product_id, warehouse_id))

inventory_logs(id PK, product_id, warehouse_id,
               change, new_quantity, created_at)

suppliers(id PK, name)

supplier_products(supplier_id FK, product_id FK)

product_bundles(bundle_id FK, component_id FK, quantity)

# Questions TO Ask Product Team:

1. Is sku unique globally or per company?
2. Should inventory updates be real-time or batched?
3. Is bundle price fixed or calculated from components?
4. do we to keep track of bundel?