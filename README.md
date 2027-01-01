import json
import os
from datetime import datetime

DATA_FILE = "weather_observations.json"


def load_data():
    if not os.path.exists(DATA_FILE):
        return []

    try:
        with open(DATA_FILE, "r", encoding="utf-8") as file:
            data = json.load(file)
            return data if isinstance(data, list) else []
    except (OSError, json.JSONDecodeError):
        print("Warning: Could not load saved observations.")
        return []


def save_data(data):
    try:
        with open(DATA_FILE, "w", encoding="utf-8") as file:
            json.dump(data, file, indent=4)
    except OSError:
        print("Error: Could not save observations.")


def add_observation(data):
    date = input("Observation date (YYYY-MM-DD): ").strip()

    try:
        datetime.strptime(date, "%Y-%m-%d")
    except ValueError:
        print("Invalid date format.")
        return

    if any(item.get("date") == date for item in data):
        print("An observation already exists for this date.")
        return

    try:
        temperature = float(input("Temperature in Celsius: "))
        humidity = float(input("Humidity percentage (0-100): "))

        if not 0 <= humidity <= 100:
            raise ValueError
    except ValueError:
        print("Enter valid numeric values. Humidity must be between 0 and 100.")
        return

    condition = input("Weather condition: ").strip()

    if not condition:
        print("Weather condition cannot be empty.")
        return

    observation_id = max(
        (item.get("id", 0) for item in data),
        default=0
    ) + 1

    data.append({
        "id": observation_id,
        "date": date,
        "temperature": temperature,
        "humidity": humidity,
        "condition": condition
    })

    save_data(data)
    print("Weather observation saved.")


def show_observations(data):
    if not data:
        print("No observations available.")
        return

    print("\n=== Weather Observations ===")

    for item in sorted(data, key=lambda x: x.get("date", "")):
        print(
            f"\nID: {item['id']}"
            f"\nDate: {item['date']}"
            f"\nTemperature: {item['temperature']} C"
            f"\nHumidity: {item['humidity']}%"
            f"\nCondition: {item['condition']}"
        )


def search_observation(data):
    date = input("Enter date to search (YYYY-MM-DD): ").strip()

    for item in data:
        if item.get("date") == date:
            print("\nObservation found:")
            print(json.dumps(item, indent=4))
            return

    print("No observation found for this date.")


def delete_observation(data):
    try:
        observation_id = int(input("Observation ID: "))
    except ValueError:
        print("Invalid ID.")
        return

    for item in data:
        if item.get("id") == observation_id:
            data.remove(item)
            save_data(data)
            print("Observation deleted.")
            return

    print("Observation not found.")


def show_statistics(data):
    if not data:
        print("No data available for statistics.")
        return

    temperatures = [
        item["temperature"]
        for item in data
        if isinstance(item.get("temperature"), (int, float))
    ]

    humidities = [
        item["humidity"]
        for item in data
        if isinstance(item.get("humidity"), (int, float))
    ]

    if not temperatures:
        print("No valid temperature data available.")
        return

    print("\n=== Weather Statistics ===")
    print(f"Total observations: {len(data)}")
    print(f"Average temperature: {sum(temperatures) / len(temperatures):.2f} C")
    print(f"Highest temperature: {max(temperatures):.2f} C")
    print(f"Lowest temperature: {min(temperatures):.2f} C")

    if humidities:
        print(f"Average humidity: {sum(humidities) / len(humidities):.2f}%")


def main():
    data = load_data()

    while True:
        print("\n=== Weather Observation Journal ===")
        print("1. Add observation")
        print("2. View all observations")
        print("3. Search by date")
        print("4. Delete observation")
        print("5. Show statistics")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_observation(data)
        elif choice == "2":
            show_observations(data)
        elif choice == "3":
            search_observation(data)
        elif choice == "4":
            delete_observation(data)
        elif choice == "5":
            show_statistics(data)
        elif choice == "6":
            print("Goodbye!")
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
