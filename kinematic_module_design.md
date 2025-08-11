# Kinematic Data Extraction and Integration Module: Detailed Design

## 1. Module Overview

The Kinematic Data Extraction and Integration Module plays a crucial role in deriving higher-level motion parameters from pose estimation data. Its primary function is to consume timestamped pose keypoints (typically from the Video Processing Module) and calculate various kinematic features such as joint angles, segment velocities, and accelerations. These features quantify human movement dynamics.

While the primary input is pose data, the module could theoretically be extended to incorporate data directly from Inertial Measurement Units (IMUs) or other motion sensors. In such cases, it would involve similar calculations (orientation, velocity, acceleration) but from different raw data (e.g., gyroscope, accelerometer readings). For this document, the focus remains on pose-derived kinematics.

## 2. Input

*   **Primary Source:**
    *   Kafka Topic: `pose_estimation_data`
    *   Content: JSON objects as defined in the Video Processing Module design, containing `timestamp_utc`, `source_id`, and arrays of pose keypoints (e.g., `pose_keypoints_2d_normalized`, `pose_keypoints_3d_world`).
*   **Data Format (from `pose_estimation_data`):**
    *   JSON objects containing:
        *   `timestamp_utc`: The original frame timestamp.
        *   `source_id`: Identifier of the video source.
        *   `pose_keypoints_2d_normalized`: Array of objects, each with `id`, `name`, `x`, `y`, `visibility`. Coordinates are normalized to image dimensions.
        *   `pose_keypoints_3d_world`: (Preferred if available) Array of objects, each with `id`, `name`, `x`, `y`, `z`, `visibility`. Coordinates are in meters in a world coordinate system.
*   **(Optional) Secondary Source (Illustrative for future extension):**
    *   Kafka Topic: `imu_raw_data`
    *   Content: JSON objects containing `timestamp_utc`, `sensor_id`, `accelerometer_data: [x,y,z]`, `gyroscope_data: [x,y,z]`, `magnetometer_data: [x,y,z]`.
    *   *Processing for direct IMU data would involve sensor fusion (e.g., AHRS algorithms like Madgwick or Mahony to get orientation) followed by derivation of linear acceleration and angular velocity in a consistent reference frame. This is a separate, complex pipeline not detailed further here but for which this module could be a host.*

## 3. Core Components & Logic

### 3.1. Data Consumer

*   **Technology:** Python Kafka client (e.g., `kafka-python` or `confluent-kafka-python`).
*   **Description:**
    *   Subscribes to the `pose_estimation_data` Kafka topic.
    *   Consumes JSON messages containing pose landmark data.
    *   Operates as part of a consumer group for scalability.
    *   Deserializes JSON messages into Python objects/dictionaries.

### 3.2. Kinematic Calculator

This component requires buffering or windowing of incoming pose data frames to compute time derivatives. A sliding window approach is common.

*   **Input:** A short sequence (window) of pose data objects for the same `source_id`, ordered by `timestamp_utc`. The window size depends on the desired smoothing and the order of derivatives (e.g., 3-5 frames for velocity, more for acceleration if aggressive smoothing is needed).

*   **Buffering/Windowing Logic:**
    *   The module will maintain a short buffer (e.g., a dictionary of lists, keyed by `source_id`) of recent pose data frames.
    *   When a new frame arrives, it's added to the buffer for its source.
    *   Once enough frames are in the buffer for a given `source_id` to form a complete window around a target frame (e.g., the central frame in the window), kinematic calculations are performed for that target frame.

*   **Joint Angle Calculation:**
    *   **Method:**
        *   **3D Data (`pose_keypoints_3d_world`):** Preferred. For a joint (e.g., left elbow), define two vectors:
            1.  Vector 1: From the proximal joint (left shoulder) to the joint of interest (left elbow).
            2.  Vector 2: From the distal joint (left wrist) to the joint of interest (left elbow).
            *   The angle is calculated using the dot product formula: `angle = acos( (V1 . V2) / (||V1|| * ||V2||) )`.
            *   The result is typically in radians, convertible to degrees.
        *   **2D Data (`pose_keypoints_2d_normalized`):** Similar vector logic, but calculations are in the 2D plane. `atan2` can be used to get signed angles if a reference direction is defined. 2D angles are projections and can be misleading for out-of-plane movements.
    *   **Output:** Angles in degrees (common for interpretation) or radians.
    *   **Relevant Joints:** Predefined set of joints for analysis (e.g., elbows, knees, shoulders, hips, neck). The specific keypoint IDs/names from MediaPipe Pose will be used.

*   **Velocity Calculation:**
    *   **Method:** Finite differences on keypoint positions over time.
        *   Let `pos(t)` be the position (x, y, or z coordinate) of a keypoint at time `t`.
        *   Let `delta_t` be the time difference between frames.
        *   **Backward difference (simplest for real-time):** `velocity(t) = (pos(t) - pos(t-1)) / delta_t`.
        *   **Central difference (more accurate, requires future frame):** `velocity(t) = (pos(t+1) - pos(t-1)) / (2 * delta_t)`. This is suitable if a small latency is acceptable.
    *   **Input:** `pose_keypoints_3d_world` (for m/s) or `pose_keypoints_2d_normalized` (for pixels/frame or normalized_units/sec if `delta_t` is used).
    *   **Output:** Components `vx`, `vy`, `vz` (for 3D) or `vx`, `vy` (for 2D), and resultant speed. Units: m/s or pixels/s.

*   **Acceleration Calculation:**
    *   **Method:** Finite differences on velocity data (which itself is derived from position).
        *   `acceleration(t) = (velocity(t) - velocity(t-1)) / delta_t` (using backward difference for velocity).
        *   Or, using central difference on position data twice if latency allows.
    *   **Input:** Calculated velocity components.
    *   **Output:** Components `ax`, `ay`, `az` or `ax`, `ay`. Units: m/s² or pixels/s².

*   **Center of Mass (COM) Estimation (Optional but useful):**
    *   **Method:** If `pose_keypoints_3d_world` are available.
        1.  Define a biomechanical model: A set of body segments (e.g., head, torso, upper arm, forearm, hand, thigh, shank, foot) based on the available keypoints.
        2.  Use segmental mass proportions and center of mass location proportions (e.g., from de Leva 1996, or Dempster data). These define each segment's mass as a percentage of total body mass, and the location of its individual COM as a percentage of its length.
        3.  Calculate the COM of each segment based on the 3D positions of its defining keypoints.
        4.  Calculate the whole-body COM as the weighted average of the individual segment COMs: `COM_total = sum(COM_segment_i * mass_proportion_i) / sum(mass_proportion_i)`.
        *   *(Note: Total body mass is needed if absolute COM is required, otherwise relative COM can be found. For some applications, a simplified COM based only on major trunk keypoints might suffice.)*
    *   **Output:** COM coordinates (X, Y, Z) in meters.

*   **Handling of 2D vs. 3D Data:**
    *   **2D Data:** Calculations are performed on normalized (0-1 range) or pixel coordinates. Velocities/accelerations are in pixels/sec or pixels/sec². Joint angles are 2D projections. Susceptible to perspective distortion. Useful for relative motion in the image plane.
    *   **3D World Data (`pose_keypoints_3d_world` from MediaPipe Pose):** Highly preferred. Provides metric measurements (meters). Velocities/accelerations are in m/s and m/s². Joint angles are true 3D angles. COM estimation is more meaningful. Less susceptible to perspective errors if the 3D pose estimation is accurate.

*   **Smoothing:**
    *   Derivatives (velocity, acceleration) amplify noise present in the input pose data.
    *   **Techniques:**
        *   **Moving Average Filter:** Applied to keypoint positions *before* derivative calculation, or to the calculated velocities/accelerations. Simple but can attenuate real signal peaks.
        *   **Savitzky-Golay Filter (`scipy.signal.savgol_filter`):** Fits a polynomial to a window of data, then calculates the derivative from the polynomial. Better at preserving signal features than a simple moving average. Can be applied to position data before differentiation or directly to compute smoothed derivatives.
    *   The choice of filter and its parameters (window length, polynomial order) depends on the signal's noise characteristics and desired responsiveness.

*   **Libraries:** `numpy` for vectorized calculations, `scipy.signal` for filters.

### 3.3. Timestamping Mechanism

*   **Description:**
    *   Each set of calculated kinematic parameters must be associated with a precise timestamp.
    *   If a central difference method is used for derivatives (requiring frames `t-1`, `t`, `t+1`), the calculated kinematics for frame `t` should be timestamped with the original timestamp of frame `t` (`source_pose_timestamp`).
    *   If backward differences are used (frame `t` and `t-1`), the kinematics can be associated with frame `t`'s timestamp.
    *   Consistency is paramount. The output JSON should clearly state which pose frame's timestamp the kinematics correspond to.
    *   All timestamps should be in UTC ISO 8601 format.

### 3.4. Output Formatter

*   **Data Structure (JSON):**
    ```json
    {
      "source_id": "camera_001", // Identifier for the video source, from input
      "timestamp_utc": "2023-10-27T10:30:05.123Z", // Timestamp of the current reference pose frame
      "processing_module_version": "1.0.0",
      "kinematic_parameters": {
        "joint_angles_3d": [ // Example if 3D keypoints were used
          {"joint_name": "left_elbow", "angle_deg": 120.5},
          {"joint_name": "right_knee", "angle_deg": 165.2},
          // ... other calculated angles
        ],
        "keypoint_velocities_3d_mps": [ // m/s, if 3D world keypoints were used
          {"keypoint_name": "left_wrist", "vx": 0.15, "vy": -0.05, "vz": 0.02, "speed": 0.16},
          {"keypoint_name": "right_ankle", "vx": 0.30, "vy": 0.10, "vz": -0.01, "speed": 0.31},
          // ... velocities for other keypoints or COM
        ],
        "keypoint_accelerations_3d_mps2": [ // m/s^2, if 3D world keypoints were used
          {"keypoint_name": "left_wrist", "ax": 0.05, "ay": -0.01, "az": 0.005, "magnitude": 0.051},
          // ... accelerations for other keypoints or COM
        ],
        "center_of_mass_3d_m": { // Optional
            "x": 0.05, "y": 0.85, "z": -0.10
        }
        // Could also include 2D parameters if those were calculated
        // "joint_angles_2d": [...],
        // "keypoint_velocities_2d_pixels_per_sec": [...]
      },
      "window_size_frames": 5, // Number of pose frames used for calculation (e.g., for central differences)
      "smoothing_method": "Savitzky-Golay", // e.g., "None", "MovingAverage", "Savitzky-Golay"
      "source_pose_timestamp": "2023-10-27T10:30:05.123Z" // Explicitly the timestamp from pose_estimation_data
    }
    ```
*   **Destination:**
    *   Kafka topic: `kinematic_features_data`
    *   Messages serialized as JSON strings (or Avro/Protobuf).

## 4. Error Handling

*   **Missing Keypoints in Input Data:**
    *   **Detection:** `visibility` score of keypoints from MediaPipe Pose is below a threshold, or keypoints are `null`/absent.
    *   **Strategy:**
        *   **Interpolation (use with caution):** For short gaps (1-2 frames), linear interpolation of keypoint positions might be acceptable before calculating kinematics. Clearly flag interpolated data.
        *   **Skip Calculation:** If critical keypoints for a specific kinematic parameter are missing or unreliable, that parameter should not be calculated for the current frame. Output `null` or omit the parameter.
        *   Log the missing data event.
*   **Insufficient Data for Derivatives:**
    *   **Detection:** Buffer for a `source_id` does not yet have enough frames to form a complete window for derivative calculation (especially at the beginning of a stream).
    *   **Strategy:** Wait for more frames. No output is generated until a valid window is available.
*   **Noise Amplification:**
    *   **Detection:** Calculated velocities or accelerations show extreme, non-physiological values.
    *   **Strategy:**
        *   Tune smoothing filters (window size, polynomial order for Savitzky-Golay).
        *   Implement outlier detection on calculated kinematics. Flag or cap physiologically implausible values.
        *   Log warnings if noise levels seem excessively high.
*   **Stale Data / Synchronization Issues:**
    *   **Detection:** Timestamps of incoming pose data are out of order or show large gaps.
    *   **Strategy:** Log such occurrences. The windowing mechanism should handle minor out-of-order arrivals if keyed by timestamp, but large gaps will prevent derivative calculation.
*   **Logging:** Structured JSON logs for errors, warnings (e.g., high noise, missing data), and key processing steps.

## 5. Scalability Considerations

*   **Horizontal Scaling:** The module can be scaled by running multiple instances. Each instance processes a subset of `source_id` streams based on Kafka partition assignment.
*   **State Management:** The primary state is the short buffer of recent pose frames for each active `source_id`. This state is relatively small and managed per instance. If an instance fails, the buffered state for its assigned sources is lost, and processing for those sources will restart (requiring buffer refill) when another instance picks up the partition. This is generally acceptable.
*   **Efficient Computation:** Leverage NumPy for array operations and optimized SciPy functions to ensure calculations are performed efficiently.

## 6. Key Dependencies

*   **Core Libraries:**
    *   `numpy`: For all numerical array manipulations.
    *   `scipy` (specifically `scipy.signal`): For filtering (Savitzky-Golay, moving average).
*   **Messaging:**
    *   `kafka-python` or `confluent-kafka-python`: For Kafka communication.
*   **Utilities:**
    *   `python-dotenv`: For configuration.
    *   `python-json-logger` (recommended for structured logging).

---
This design document outlines the Kinematic Data Extraction and Integration Module. The choice of specific algorithms (e.g., for COM), filter parameters, and window sizes will require empirical tuning based on the characteristics of the pose estimation data and the application's requirements.
