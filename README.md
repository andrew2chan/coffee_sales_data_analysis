# coffee_sales_data_analysis

The dataset for this can be found [here](https://www.kaggle.com/datasets/navjotkaushal/coffee-sales-dataset).

The idea of this project is to find trends within the data. Possible questions we can be asking could be:
- What products are selling and what aren't?
- Assuming it is summer, what products are selling the best so that we can highlight or recommend it?
- Are there specific timeframes that products sell better?

## Data cleaning

The first step that I decided to take was to replace all blanks with the null value. This will ensure that we won't have a mix of values that consist of empty spaces as well as nulls.

## Exploring data

The first immediate question that I had was what is selling and what isn't selling?

![List of coffee counts](assets/coffee_counts.png)

Immediately we can see that there are 4 major items that are more popular than the rest. Since this is a coffee shop, I would assume that they would have signs or chalkboards outside their shop advertising products.
A coffee shop staff would potentially change the signs based on the time to the day to promote different items throughout the day, so the next step would be to identify possible times of days that we can advertise things.

![List of coffee counts](assets/coffee_with_time_of_day.png)

Looking at the numbers, we can see a few trends.
- Americanos are more popular during morning / afternoon
- Americanos with Milk are popular overall, but especially in the Morning
- Cappucinos aren't too popular, but they are more popular at night
- Lattes are popular all day long

Some possible suggestions at this point without digging further would be:
- Ensure we are heavily stocked with Americanos in the mornings and afternoon
- Since Lattes and Americano with Milk is already popular, try pushing more promotions for these 2