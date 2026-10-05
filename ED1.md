import datetime
import calendar


class PerpetualCalendar:
    """
    Perpetual Calendar System simulating a digital display device.
    
    Features & Specifications based on system matrix:
    - Calculates date, day of week, and leap years
    - Supports year searches (historical & future up to 2099+)
    - Alarms, auto time sync, radio signal sync simulation
    - Approximate temperature reading
    - Input validation and error handling[cite: 1]
    - Power and battery status tracking[cite: 1]
    """

    def __init__(self, backlight_brightness=50, night_dimmer_enabled=False):
        # Hardware & Display Specs
        self.backlight_brightness = backlight_brightness  # LCD backlight percentage[cite: 1]
        self.night_dimmer_enabled = night_dimmer_enabled  # Default: No auto dimmer[cite: 1]
        self.language = "English"  # Multi-language support: No[cite: 1]
        
        # System State
        self.is_powered_on = True  # Runs on battery, shuts down without power[cite: 1]
        self.battery_powered = True  # Powered by battery[cite: 1]
        self.internet_connected = True  # Shows internet access[cite: 1]
        self.radio_sync_active = True  # Syncs via radio signals / atomic clock[cite: 1]
        self.alarms = []  # User alarms[cite: 1]

    def check_leap_year(self, year: int) -> bool:
        """Determines if a given year is a leap year."""
        return calendar.isleap(year)

    def calculate_day_of_week(self, year: int, month: int, day: int) -> str:
        """
        Uses day calculation algorithm to determine the day of the week for past or future dates.
        Supports past years and future years beyond 2099[cite: 1].
        """
        try:
            target_date = datetime.date(year, month, day)
            return target_date.strftime("%A")
        except ValueError:
            return "Error: Invalid Date Format or Out of Range"

    def search_date(self, year: int, month: int, day: int) -> dict:
        """
        Lookup a specific date in history or the future[cite: 1].
        Includes validation rules for wrong date entry[cite: 1].
        """
        try:
            target_date = datetime.date(year, month, day)
            day_name = target_date.strftime("%A")
            is_leap = self.check_leap_year(year)
            
            return {
                "status": "Success",
                "date": str(target_date),
                "day_of_week": day_name,
                "is_leap_year": is_leap
            }
        except ValueError as e:
            # Handles invalid dates (e.g., Feb 30th)
            return {"status": "Error", "message": f"Input Validation Alert: {str(e)}"}

    def set_alarm(self, time_str: str):
        """Sets a visual/audio alarm reminder[cite: 1]."""
        self.alarms.append(time_str)
        return f"Alarm set for {time_str}"

    def auto_time_sync(self) -> str:
        """Simulates time synchronization via network or radio signals[cite: 1]."""
        if self.internet_connected or self.radio_sync_active:
            now = datetime.datetime.now()
            return f"System Auto-Synced: {now.strftime('%Y-%m-%d %H:%M:%S')}"
        return "Sync Failed: Signal unavailable."

    def get_temperature(self, current_sensor_val: float) -> str:
        """Displays approximate temperature reading[cite: 1]."""
        # Sensor tolerance variance (+/- 1.5 degrees approx.)
        approx_temp = round(current_sensor_val, 1)
        return f"Approx. Temperature: {approx_temp}°C"

    def handle_power_loss(self):
        """Triggers automatic shutdown sequence when primary power fails[cite: 1]."""
        self.is_powered_on = False
        return "Power failure detected. System executing automatic shutdown sequence."


# --- Example Usage & Testing ---
if __name__ == "__main__":
    cal = PerpetualCalendar()

    print("--- Auto Time Synchronization ---")
    print(cal.auto_time_sync())

    print("\n--- Day Calculation (Past/Future Years) ---")
    # Date search for year beyond 2099[cite: 1]
    res_2105 = cal.search_date(2105, 5, 14)
    print(f"Date 2105-05-14: {res_2105}")

    print("\n--- Leap Year Calculation ---")
    print(f"Is 2024 a leap year? {cal.check_leap_year(2024)}")
    print(f"Is 2100 a leap year? {cal.check_leap_year(2100)}")

    print("\n--- Invalid Date Handling ---")
    # Testing erroneous input[cite: 1]
    err_res = cal.search_date(2023, 2, 30)
    print(f"Entering wrong date (2023-02-30): {err_res}")

    print("\n--- Temperature Tracking ---")
    print(cal.get_temperature(24.36))

    print("\n--- Power Safety Handling ---")
    print(cal.handle_power_loss())