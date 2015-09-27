# Fomulas

List of formulas used in Hotel Sims and their locations.


Banking Tab: [Location: UICanvas/Tabs/BankingMenu]{BankingReport.cs}

	Loan Calculation: 
		paybackTotal = (amount_Borrowed * (interestRate/12))
				_____________________________________
				(1-(1+(interestRate/12))^-loan_duration)
		

Restaurant Tab:  [Location: GameController/RestaurantController]{Restaurant.cs}

	Staff Productivity:
		StaffMember_of_food_and_beverage * (baseProductivity*training)*Happiness/100
				(calculation done inside StaffMember.cs)

	Food_Price_Ratio/Drink_Price_Ratio:
		medianFoodPrice_Of_Restaurant/Bar_Level / current_Food/Drink_Price
				(median prices set in this script, restaurant/bar level set in MasterReference)

	Number of Customers per month:
		Number of bookings in the month.

	Customer Purchase/Leaving:(either they stay and eat or leave)
		RandomGenerator(Condition_Of_The_Restaurant(out of 100) * Food_Price_Ratio/Drink_Price_Ratio)
				(if condition is 100 and price ratio is 1 or greater you have 100% chance of a paying customer)

Refurbish Tab: [Location: GameController/RefurbishmentCTR]{Refurbishment.cs}

	
