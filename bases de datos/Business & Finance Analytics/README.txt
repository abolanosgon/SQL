Business & Finance Analytics

Overview
This database simulates the commercial and financial activity of a mid-sized company: customers, products, sales orders, payments, and operating expenses. It is designed for practicing revenue analysis, profitability, cash flow, and business KPIs.

What you’ll find in this dataset

	customers
	Information about individual and business customers:

		Name, country, industry, region, signup date

		Some rows intentionally have NULL values in fields like industry or region to simulate 			incomplete data.

	products
	Product catalog with:

		Category

		Unit cost

		Unit price

		Launch date

		Status (Active / Discontinued)
		Some products have negative margins (price < cost) to simulate pricing issues.

	orders
	Sales orders with:

		Customer

		Order date

		Status (Completed, Cancelled, Returned)

		Payment method

	order_details
	Line items for each order:

		Product

		Quantity

		Unit price

		Discount
		Includes:

		Very high discounts

		Negative discounts (data entry errors)

		Extreme quantities (outliers)

	payments
	Payments linked to orders:

		Payment date

		Payment amount

		Payment status (Paid, Pending, Failed)
		Includes realistic inconsistencies:

		Payments dated before the order date

		Payment amounts that don’t match the calculated order total

		Cancelled orders with Paid payments

	expenses
	Operating expenses:

		Date, category (Rent, Payroll, Utilities, Marketing, etc.), amount

		Department and region
		Includes outliers (very large or very small amounts) and some missing regions.

	time_dim
	Time dimension to support time-based analysis (year, quarter, month, week, day).

	regions
	Geographic regions with country and currency.

	Example analyses

		Revenue, cost, and gross margin by month, product, region, or customer.

		Profitability analysis: revenue vs expenses by month or department.

		Identifying the most profitable customers and products.

		Detecting inconsistencies between payments and order totals.

		Analyzing the impact of discounts on margin.