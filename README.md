# Handoff-mechanism
Simulating handoff mechanisms helps visualize and evaluate the performance of different types of handoffs (e.g., hard vs. soft) in a controlled environment.
It is used for
1.Studying handoff latency
2.Understanding call drop rates
3.Analyzing signal strength behavior
4.Comparing handoff strategies (based on RSSI, speed, distance, etc.)
import numpy as np
import matplotlib.pyplot as plt

# Constants
d0 = 1  # reference distance
P0 = -30  # power at reference distance (dBm)
path_loss_exponent = 3  # urban environment
hysteresis = 3  # dB difference needed to trigger handoff

# Distance parameters
max_distance = 1000  # distance between two base stations
user_positions = np.arange(0, max_distance + 1, 10)

# RSSI calculation function (log-distance path loss model)
def rssi(P0, d, d0, n):
    return P0 - 10 * n * np.log10(d / d0)

# Initialize arrays
rssi_bs1 = []
rssi_bs2 = []
serving_bs = []

for d in user_positions:
    d1 = max(d, 1)  # distance to BS1
    d2 = max(max_distance - d, 1)  # distance to BS2

    rssi1 = rssi(P0, d1, d0, path_loss_exponent)
    rssi2 = rssi(P0, d2, d0, path_loss_exponent)

    rssi_bs1.append(rssi1)
    rssi_bs2.append(rssi2)

    # Handoff logic: switch when RSSI from BS2 > RSSI from BS1 + hysteresis
    if rssi2 > rssi1 + hysteresis:
        serving_bs.append("BS2")
    else:
        serving_bs.append("BS1")

# Convert to numpy arrays
rssi_bs1 = np.array(rssi_bs1)
rssi_bs2 = np.array(rssi_bs2)

# Plotting
plt.figure(figsize=(12, 6))
plt.plot(user_positions, rssi_bs1, label="RSSI from BS1")
plt.plot(user_positions, rssi_bs2, label="RSSI from BS2")
plt.axvline(x=user_positions[serving_bs.index('BS2')], color='red', linestyle='--', label='Handoff Point')
plt.xlabel("User Distance from BS1 (m)")
plt.ylabel("Received Signal Strength (dBm)")
plt.title("Handoff Simulation Based on RSSI")
plt.legend()
plt.grid(True)
plt.show()

# Print handoff point
handoff_index = serving_bs.index('BS2')
print(f"Handoff occurred at position: {user_positions[handoff_index]} meters")
