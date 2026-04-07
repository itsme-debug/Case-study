#issues:

1. No input validation done 
2. No sku uniqueness checked 
3. price can be decimal number but not validated
4. we have two seprate commits which compromises atomicity
5. product can not have warehouse_id because it same product can exist in multiple warehouse.

#problems in production:


1. data coruption: Product created but inventory fails.
2. chance of duplicate sku , breaks business logic.
3. cannot supprt multi warehouse inventory .


@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json 

    # 1. input validation: to check if the required fields are available

    required_fields = ['name', 'sku', 'price']
    for field in required_fields:
        if field not in data:
            return jsonify({"error": f"{field} is required"}), 400


    # 2.Checked SKU uniqueness: it checks if there is any existing product with same sku 

    existing_product = Product.query.filter_by(sku=data['sku']).first()
    if existing_product:
        return jsonify({"error": "SKU already exists"}), 409

    # 3.Validate price: To check if price is valid number and also handling decimal number

    try:
        price = Decimal(str(data['price']))
        if price < 0:
            return jsonify({"error": "Price cannot be negative"}), 400
    except:
        return jsonify({"error": "Invalid price format"}), 400


    # 4.To solve atomicity issue we use try - except:
    try:
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=price
        )
        db.session.add(product)
        db.session.commit()  

      
        warehouse_id = data.get('warehouse_id')

        if warehouse_id:
            inventory = Inventory(
                product_id=product.id,
                warehouse_id=warehouse_id,
                quantity=quantity
            )
            db.session.add(inventory)
            db.session.commit()

        return {"message": "Product created", "product_id": product.id}, 200

    except Exception as e:
        return jsonify({"error": str(e)})