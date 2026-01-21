Supply Chain & Operations Analytics

Overview
This database is designed for supply chain and operations analytics: suppliers, purchase orders, inventory, customer orders, shipments, and carrier performance. It includes a large inventory movements table to support stock and flow analysis.

What you’ll find in this dataset

	warehouses
	Distribution centers / warehouses:

		Code, name, country, region, city

		Capacity (in pallets)

		Active/closed status

	suppliers
	Supplier master data:

		Name, code, country, region

		Average lead time (days)

		On-time delivery rate (on_time_rate), with some values <0 or >1 to simulate dirty data

		Status (Active, Inactive, Blacklisted)

	customers
	Customer / delivery point master:

		Name, code, segment (Retail, Wholesale, E-commerce, Marketplace)

		Country, region, city

	products
	SKU catalog:

		SKU, name, category

		Unit cost, unit price

		Weight and volume per unit

		Status (Active / Discontinued)
		Some SKUs have unit price lower than cost to simulate margin problems.

	time_dim
	Time dimension for temporal analysis.

	carriers

	Transportation providers:

		Name, mode (Truck, Air, Sea, Rail, etc.)

		Service level (Standard, Express, Economy)

		On-time rate (with some unrealistic values for data quality checks)

	Purchase-related tables: purchase_orders, purchase_order_items

	Purchase orders to suppliers:

		Supplier, warehouse, PO date, expected delivery date, actual delivery date

		Status (Open, Partially Received, Closed, Cancelled)

		Currency

	Line items per PO:

		Product, ordered quantity, received quantity, unit cost, line status
		Includes:

		Expected or actual delivery dates before the PO date

		Partially received POs

		Received quantities greater than ordered

		NULL received quantities

	Customer order tables: customer_orders, customer_order_items

	Customer orders:

		Customer, warehouse, order date, promised ship date

		Status (Open, Partially Shipped, Shipped, Cancelled)

		Sales channel (Online, Retail, B2B, Marketplace)

	Order line items:

		Product, ordered quantity, allocated quantity, unit price, line status
		Includes:

			Promised ship dates earlier than the order date

			Allocated quantities < or > ordered quantities

			Cancelled and backordered lines

	Shipment tables: shipments, shipment_items

	Shipments:

		Shipment number, order, warehouse, customer, carrier

		Shipment date, promised delivery date, actual delivery date

		Status (Created, In Transit, Delivered, Delayed, Returned)

		Shipping method (Ground, Air, Sea, Economy)

	Shipment items:

		Product, shipped quantity, unit price, line status (Shipped, Returned, Damaged)
	Includes:

	Early deliveries, late deliveries, and shipments still in transit

	Returns and damaged items

	inventory_movements
	The main high-volume operations table. Each row is an inventory movement:

	Warehouse, product, movement date

	Movement type:

			IN, OUT, ADJUSTMENT, RETURN_IN, RETURN_OUT, etc.

		Quantity (includes positive, negative, and large outliers)

		Related document type (PO, ORDER, OTHER) and ID

		Reason code (CycleCount, Damage, Shrink, CustomerReturn, DataFix)

		COents (e.g. “Imported from legacy system”, “Manual correction”)

	This table is ideal for:

		Stock calculations over time

		Turnover and inventory days

		Shrinkage and adjustment analysis

		Data quality checks on inventory behavior

	Example analyses

		Inventory turnover and days of inventory by product and warehouse.

		Supplier reliability: actual lead time vs expected, and on-time delivery.

		Fill rate and OTIF (On Time In Full) per customer, region, or carrier.

		Backorders and partially fulfilled orders.

		Detection of suspicious inventory adjustments and negative stock behavior.