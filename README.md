
import pandas as pd
import matplotlib.pyplot as plt

# Logistics Data Analysis

data = {
    "Product": ["Rice", "Wheat", "Oil", "Sugar", "Rice"],
    "Quantity": [100, 150, 80, 120, 90],
    "Delivery_Days": [2, 3, 1, 4, 2],
    "Cost": [5000, 6000, 4000, 4500, 4800]
}

df = pd.DataFrame(data)

# Display dataset
print("Logistics Dataset:")
print(df)

# Calculate KPIs
total_quantity = df["Quantity"].sum()
average_delivery = df["Delivery_Days"].mean()
total_cost = df["Cost"].sum()

print("\nLogistics KPIs")
print("Total Quantity:", total_quantity)
print("Average Delivery Days:", average_delivery)
print("Total Logistics Cost:", total_cost)

# Product-wise analysis
print("\nProduct-wise Quantity:")
print(df.groupby("Product")["Quantity"].sum())

# Visualize data
df.groupby("Product")["Quantity"].sum().plot(
    kind="bar", title="Product-wise Demand"
)

plt.xlabel("Product")
plt.ylabel("Quantity")
plt.tight_layout()
plt.show()
