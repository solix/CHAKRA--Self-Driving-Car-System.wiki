# Steering

# Throttle
Published throttle values are in the range 0 to 1.

# Brake
Published brake values are in units of torque (N*m). The values for brake are computed by using the desired acceleration, the weight of the vehicle, and the wheel radius.

`brake = (vehicle_mass + fuel_capacity * GAS_DENSITY) * acceleration * wheel_radius`

The single parameters are defined differently between the simulator and Carla.