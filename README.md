# Temperature_Monitoring_Mohd-Anis_202501100700094_ECE_B
import random
import time

# Accept minimum and maximum temperature from user
min_temp = float(input("Enter minimum temperature limit: "))
max_temp = float(input("Enter maximum temperature limit: "))

print("\nTemperature Monitoring Started...\n")

while True:
    # Generate random temperature between 0 and 100
    temp = random.randint(0, 100)
    
    print("Current Temperature:", temp)

    # Compare with limits
    if temp > max_temp:
        print("Alert: Temperature is too high")
    elif temp < min_temp:
        print("Alert: Temperature is too low")
    else:
        print("Temperature is within acceptable limit")

    print("-----------------------------")

    # Wait for 2 seconds
    time.sleep(2)
