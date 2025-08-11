# Data Fusion and Synchronization Layer: Detailed Design

## 1. Layer Overview

The Data Fusion and Synchronization Layer is a critical central component in the Multi-Source Analysis Platform. Its primary responsibility is to consume processed data streams from various independent modules – specifically pose estimation, biometric feature extraction, and kinematic parameter calculation. It then intelligently combines these streams into a single, time-synchronized dataset. This unified dataset allows for holistic analysis by correlating events and patterns across different modalities (e.g., how a specific movement, identified by pose and kinematics, relates to physiological responses captured by biometric sensors).

The accuracy and effectiveness of the entire platform heavily rely on the precision of this synchronization process.

## 2. Input Streams

The layer subscribes to the output topics of the upstream feature extraction modules:

*   **Pose Data:**
    *   Kafka Topic: `pose_estimation_data`
    *   Content: JSON objects with `source_id`, `timestamp_utc` (frame-specific), and pose keypoints. This stream is often considered the "master" or "pacemaker" stream due to its typically regular frame-based output.
*   **Biometric Features:**
    *   Kafka Topic: `biometric_features_data`
    *   Content: JSON objects with `source_id`, `signal_type`, `timestamp_utc_segment_start`, `timestamp_utc_segment_end`, and extracted biometric features.
    *   **Note on Timestamps:** This data is segment-based. A single message represents features extracted from a window of time (e.g., 1-5 seconds of EMG data).
*   **Kinematic Features:**
    *   Kafka Topic: `kinematic_features_data`
    *   Content: JSON objects with `source_id`, `timestamp_utc` (referencing the specific pose frame used for calculation), `source_pose_timestamp` (explicit link to the original pose data timestamp), and calculated kinematic parameters.

A common `source_id` (e.g., representing a specific recording session, subject, or primary camera view) must be present and consistent across these streams to enable correct correlation.

## 3. Core Components & Logic

### 3.1. Multi-Stream Consumer

*   **Technology:** Python Kafka client (e.g., `kafka-python` or `confluent-kafka-python`).
*   **Description:**
    *   A single consumer group (potentially with multiple instances for scalability) subscribes to all three input topics: `pose_estimation_data`, `biometric_features_data`, and `kinematic_features_data`.
    *   The consumer fetches messages, deserializes them, and passes them to the buffering and windowing mechanism.
    *   It needs to handle messages from different topics concurrently.

### 3.2. Data Buffering and Windowing Mechanism

*   **Strategy:**
    *   **Source-Specific Buffers:** For each unique `source_id` encountered, the service will maintain separate time-ordered buffers.
        *   Data structures: Python `collections.deque` (for efficient appends and pops from both ends) or sorted lists (e.g., using `bisect` module for maintaining order) are suitable for these buffers.
        *   One buffer for `pose_estimation_data`.
        *   One buffer for `kinematic_features_data`.
        *   Separate buffers for each type of biometric data (e.g., one for EMG features, one for ECG features, if they arrive on the same `biometric_features_data` topic but are distinguishable by `signal_type` or if they arrive on different topics). Alternatively, a single buffer for all `biometric_features_data` if messages contain a clear `signal_type` identifier.
    *   **Master Stream:** The `pose_estimation_data` stream, using its `timestamp_utc`, is designated as the "master" clock for synchronization. Fused records are generated based on the arrival of new pose messages.

*   **Synchronization Logic:**
    1.  **New Master Message:** When a new message (`current_pose_message`) arrives from the `pose_estimation_data` stream for a given `source_id`:
        *   Its `timestamp_utc` (let's call it `master_ts`) becomes the reference point for the current fusion cycle.
    2.  **Matching Kinematic Data:**
        *   Search the `kinematic_features_data` buffer for `source_id`.
        *   Find a message where `kinematic_message.source_pose_timestamp == master_ts` (ideal) or `kinematic_message.timestamp_utc == master_ts`.
        *   A small tolerance window (e.g., +/- 10-20ms, configurable) might be allowed if minor discrepancies are expected due to processing pipeline variations, but exact timestamp matching via `source_pose_timestamp` is preferred.
    3.  **Matching Biometric Data:**
        *   For each biometric data stream/type buffer for `source_id`:
        *   Search for a `biometric_message` where `biometric_message.timestamp_utc_segment_start <= master_ts <= biometric_message.timestamp_utc_segment_end`.
        *   This means the `master_ts` (pose frame time) falls within the time segment for which the biometric features were calculated.
        *   If multiple biometric segments overlap with `master_ts` (rare, but possible with very long segments and high pose frame rates), a rule is needed (e.g., pick the one whose start time is closest, or whose segment midpoint is closest).
    4.  **Tolerance Window (General):** While biometric data uses segment matching, a general small tolerance (e.g., configurable, +/- 50 milliseconds) can be defined for how long to wait for "late" arriving data for other streams before proceeding with fusion using available data. This helps balance completeness with latency.
    5.  **Assemble Fused Record:** Once matching (or non-matching, see below) data is identified for all streams, assemble the fused JSON object.
    6.  **Buffer Purging:**
        *   After a `master_ts` is processed, remove data from all buffers that is significantly older than this `master_ts` (e.g., older than `master_ts - MAX_ALLOWED_DELAY`, where `MAX_ALLOWED_DELAY` is a configurable duration like a few seconds). This prevents buffers from growing indefinitely. The `MAX_ALLOWED_DELAY` should be larger than the expected maximum inter-stream time skew.

### 3.3. Handling Missing Data/Mismatches

*   **Strategies:**
    *   **Exact Match:** Data is found and its timestamp aligns perfectly (or within segment for biometrics).
    *   **Forward Fill (Last Observation Carried Forward - LOCF):**
        *   If no exact match is found for a non-master stream within the tolerance window, the *last successfully matched value* for that `source_id` and stream type can be used.
        *   This should be used cautiously, for a limited duration or number of consecutive master ticks, and clearly flagged in the output. Most suitable for slowly changing biometric features. Less suitable for rapidly changing kinematics.
        *   A configurable "max_forward_fill_duration" should be implemented.
    *   **Null/Empty Placeholder:**
        *   If no data is found (either no exact match or forward fill is not applicable/exceeded its limit), a `null` value or an empty object (`{}`) is inserted for that data stream in the fused record.
        *   The `data_sources_status` field will indicate "missing_data" or "no_match".
    *   **Interpolation (Generally Avoided for Complexity):**
        *   For numeric features, if data points bracketing the `master_ts` are available, interpolation (e.g., linear) could be performed.
        *   This adds significant complexity and assumptions. For most use cases, LOCF or null placeholders are preferred for simplicity and explicitness.
    *   **Flagging:** The `data_sources_status` field in the output JSON is crucial. It should report for each data source:
        *   `status`: e.g., "available", "missing_data", "forward_filled".
        *   `timestamp_match`: e.g., "exact", "within_segment", "tolerance_match", "forward_fill_active".
        *   Original timestamps if relevant (e.g., `original_segment_start/end` for matched biometrics).

### 3.4. Output Formatter

*   **Data Structure (JSON):**
    ```json
    {
      "source_id": "camera_001", // Or a subject ID, the common identifier
      "session_id": "session_xyz_20231028", // Optional, if applicable
      "master_timestamp_utc": "2023-10-27T10:30:05.123Z", // Timestamp from pose_estimation_data
      "processing_module_version": "1.1.0",
      "fusion_method_details": { // Details about how this specific record was fused
          "pose_timestamp_used": "2023-10-27T10:30:05.123Z",
          "kinematics_timestamp_matched": "2023-10-27T10:30:05.123Z", // or source_pose_timestamp
          "biometric_match_tolerance_ms": 50
      },
      "data_sources_status": {
        "pose": {"status": "available", "timestamp_match": "exact"},
        "kinematics": {"status": "available", "timestamp_match": "exact"},
        "biometrics_emg_arm_01": {
          "status": "available",
          "timestamp_match": "within_segment",
          "original_segment_start_utc": "2023-10-27T10:30:04.500Z",
          "original_segment_end_utc": "2023-10-27T10:30:06.500Z"
        },
        "biometrics_ecg_chest_01": {
          "status": "forward_filled", // Example
          "timestamp_match": "locf_active",
          "last_known_value_timestamp_utc": "2023-10-27T10:30:03.000Z"
        },
        "biometrics_eda_hand_01": {"status": "missing_data"} // Example
      },
      "pose_data": { /* ... content from the matched pose_estimation_data message ... */ },
      "kinematic_data": { /* ... content from the matched kinematic_features_data message ... */ },
      "biometric_data": { // Object where keys are signal_type or unique sensor IDs
        "emg_arm_01": { /* ... content from biometric_features_data for EMG ... */ },
        "ecg_chest_01": { /* ... content of last known ECG data if forward_filled ... */ },
        "eda_hand_01": null // If missing
      }
    }
    ```
*   **Destination:**
    *   Kafka Topic: `fused_synchronized_data`
    *   Alternatively, data could be written directly to a data lake (e.g., S3 as Parquet files) or a time-series database that can handle wide records, if Kafka is not desired as the immediate next step for this fused data. For this design, Kafka is assumed.

## 4. State Management

*   **Stateful Nature:** This service is inherently stateful due to the buffers holding recent data for each `source_id` and each data stream.
*   **In-Memory State (Default):** For simplicity, the buffers can be maintained in memory within each service instance.
    *   **Pros:** Fast access.
    *   **Cons:** If an instance restarts, its buffered state is lost. This means a "warm-up" period is needed upon restart for that instance to repopulate its buffers and resume correct fusion for the `source_id` partitions it handles. Data during this warm-up might be incomplete.
*   **Considerations for Enhanced State Management (More Complex):**
    *   **Stream Processing Frameworks:** Tools like Apache Flink or Apache Spark Streaming have built-in mechanisms for managing state reliably (e.g., checkpointing to distributed storage). Using such a framework would make the service more resilient but adds significant operational overhead.
    *   **Kafka Offsets:** Consumer offsets are managed by Kafka, ensuring that messages are not lost if an instance restarts. However, this doesn't save the application-level buffers.
    *   **Periodic Snapshotting (Custom):** Application-level logic could periodically snapshot buffer contents to a persistent store, but this is complex to implement correctly for recovery.
*   **Initial Recommendation:** Start with in-memory state, accepting the warm-up on restart. If data loss during warm-up or the delay becomes critical, then explore framework-based state management.

## 5. Error Handling

*   **Timestamp Inconsistencies/Large Gaps:**
    *   Log warnings if timestamps are significantly out of order or if large gaps are detected in any input stream for a `source_id`.
    *   The buffer purging mechanism helps manage old data, but very late data might be missed.
*   **Buffer Overflows (Memory Issues):**
    *   Proper buffer purging is key.
    *   Implement limits on buffer sizes per `source_id` as a safeguard. If a buffer grows too large (e.g., one stream is producing vast amounts of data while others are silent for a particular `source_id`), log an error and potentially clear the buffer for that problematic source to prevent memory exhaustion.
*   **Malformed Messages:**
    *   Messages that don't conform to the expected JSON schema (e.g., missing key timestamp fields) should be caught by validation logic.
    *   Log the error and send the malformed message to a Dead-Letter Queue (DLQ) for inspection.
*   **Kafka Connection Issues:** Standard retry mechanisms with backoff for Kafka client connections.

## 6. Scalability and Performance

*   **Partitioning by `source_id`:**
    *   Input Kafka topics should be partitioned by `source_id` (or a derivative).
    *   This ensures that all messages for the same `source_id` from all input topics are processed by the same consumer instance. This is essential for maintaining correct buffer state and synchronization for that source.
*   **Consumer Instances:** Run multiple instances of the Data Fusion service as part of the same consumer group. Kafka will distribute partitions (and thus `source_id`s) among these instances.
*   **Efficient Data Structures:** Use `collections.deque` for O(1) appends/pops from either end. If searching sorted lists, use `bisect` for O(log n) searches.
*   **Concurrency:** Python's `asyncio` could be beneficial for managing concurrent Kafka consumption and internal processing if I/O operations become a bottleneck, though the Global Interpreter Lock (GIL) means CPU-bound tasks (like searching/matching) won't run in true parallel on multiple cores within a single Python process. Multi-processing or multiple service instances is the primary way to achieve CPU parallelism.

## 7. Key Dependencies

*   `kafka-python` or `confluent-kafka-python`: For Kafka communication.
*   `numpy`: Potentially for any numerical operations on timestamps or feature values if advanced matching logic (e.g., interpolation, though not primary) is implemented.
*   `python-json-logger` (recommended for structured logging).
*   Standard Python collections: `deque`, `dict`, `list`.

---
This design document outlines the Data Fusion and Synchronization Layer. The choice of buffer sizes, tolerance windows, and forward-fill strategies will require tuning based on observed data characteristics and the specific requirements for data completeness versus processing latency.
