People Analytics (HR / Workforce)

Overview
This database focuses on HR and People Analytics: headcount, turnover, absenteeism, performance, compensation, and training. It simulates a company with multiple locations, departments, and job roles.

What you’ll find in this dataset

	locations
		Company locations / offices:

			Country, region, city

	departments
	Organizational departments:

		Department name (HR, IT, Sales, Operations, etc.)

		Optional parent department (for hierarchy)

		Primary location

	job_roles
	Job roles / positions:

		Job title (Data Analyst, HR Manager, Software Engineer, etc.)

		Job family (Analytics, Engineering, Support, etc.)

		Level (Junior, Mid, Senior, Lead, C-level)

		Managerial flag (yes/no)

	employees
	Core employee information:

		First/last name

		Gender (with some rare/unusual or NULL values to simulate messy data)

		Birth date

		Hire date and termination date (if applicable)

		Employment type (Full-time, Part-time, Contractor)

		Main location, current department and job role

		Manager (another employee)

		Status (Active, On Leave, Terminated), sometimes inconsistent with termination_date

	employee_job_history
	Historical records of role/department/manager changes:

		Start and end dates

		Change reason (Promotion, Transfer, Lateral Move, Manager Change, etc.)
		Some periods may overlap intentionally to simulate legacy data issues.

	attendance_logs
	Daily attendance records:

		Employee, work date

		Check-in and check-out times (sometimes NULL or odd times like 03:00)

		Work hours (includes negative or very high values as outliers)

		Status (Present, Absent, Late, Sick, Vacation, Other)

		Work mode (On-site, Remote, Hybrid)

		Free-text notes (e.g. “Manual correction”, “Imported from old system”)

	performance_reviews
	Performance review data:

		Employee

		Review date and evaluation period

		Overall rating (normally 1–5, but with some invalid/out-of-range values)

		Goals met (%) with some values <0 or >100

		Reviewer (usually the manager)

		Comments

	salary_history
	Compensation history:

		Effective date

		Annual base salary (with some extreme outliers high/low)

		Variable bonus (may be NULL)

		Currency

		Change reason (Promotion, Annual Adjustment, Market Adjustment, etc.)

	training_programs & training_enrollments
	Training metadata and participation:

		Training catalog with type (Technical, Soft Skills, Compliance), provider, duration, 			mandatory or not.

		Employee enrollments: status (Enrolled, Completed, Dropped, No Show), 					enrollment/completion dates, score (may be NULL or out-of-range).

	time_dim
	Time dimension for year/quarter/month/week/day analysis.

Example analyses

	Turnover and retention by year, department, location, or employment type.

	Absenteeism and lateness by department or work mode (remote vs on-site).

	Relationship between training completion and performance ratings.

	Salary evolution by role, department, or location.

	Detecting data quality issues: invalid ratings, impossible work hours, inconsistent status vs 	termination date.