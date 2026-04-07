@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
def low_stock_alerts(company_id):
    alerts = []

    # Step 1: Get all warehouses of the company
    warehouses = Warehouse.query.filter_by(company_id=company_id).all()

    for warehouse in warehouses:
        # Step 2: Get inventory for each warehouse
        inventories = Inventory.query.filter_by(warehouse_id=warehouse.id).all()

        for inv in inventories:
            product = Product.query.get(inv.product_id)

            # Step 3: Get product threshold (assume field exists)
            threshold = product.low_stock_threshold

            # Step 4: Check recent sales (assume Sales table exists)
            recent_sales = Sales.query.filter_by(product_id=product.id)\
                .filter(Sales.date >= datetime.now() - timedelta(days=30))\
                .all()

            if not recent_sales:
                continue  # skip if no recent activity

            # Step 5: Check low stock condition
            if inv.quantity >= threshold:
                continue

            # Step 6: Estimate days until stockout
            avg_daily_sales = len(recent_sales) / 30
            days_until_stockout = int(inv.quantity / avg_daily_sales) if avg_daily_sales > 0 else None

            # Step 7: Get supplier (simplified: first supplier)
            supplier = SupplierProduct.query.filter_by(product_id=product.id).first()
            supplier_data = None

            if supplier:
                sup = Supplier.query.get(supplier.supplier_id)
                supplier_data = {
                    "id": sup.id,
                    "name": sup.name,
                    "contact_email": sup.contact_email
                }

            alerts.append({
                "product_id": product.id,
                "product_name": product.name,
                "sku": product.sku,
                "warehouse_id": warehouse.id,
                "warehouse_name": warehouse.name,
                "current_stock": inv.quantity,
                "threshold": threshold,
                "days_until_stockout": days_until_stockout,
                "supplier": supplier_data
            })

    return {
        "alerts": alerts,
        "total_alerts": len(alerts)
    }

# Explaination :

1.First, fetch all warehouses for the given company.
2.For each warehouse, get inventory records.
3.For each product, check if stock is below its threshold.
4.Filter only products with recent sales activity (last 30 days).
5.Calculate average daily sales to estimate stockout time.
6.Fetch supplier details for reordering.
7.Return structured alert response.

# Edge Cases :

1. No warehouses for company
2. No inventory records
3. Product has no supplier
4. Missing threshold value
5. Large data will lead to performance issue (needs optimization)