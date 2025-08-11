# Video Processing and Pose Estimation Module: Detailed Design

## 1. Module Overview

The Video Processing and Pose Estimation Module is a core component of the Multi-Source Analysis Platform. Its primary role is to consume video data (live streams or segments of pre-recorded files), perform frame-by-frame pose estimation to extract human body keypoints, and then output this structured pose data along with associated metadata for downstream synchronization, storage, and analysis. This module transforms raw video input into a quantitative representation of human movement.

## 2. Input

*   **Source:**
    *   Kafka topic: `video_raw_frames` (or `video_segments` if processing chunks of video)
    *   Data will be messages where each message contains a video frame or a reference to a video segment.
*   **Video Format:**
    *   Primarily expected: H.264 encoded frames (e.g., from IP cameras or pre-processed video files).
    *   The module should be robust to common stream wrapper formats if segments are passed (e.g., MP4 fragments). Individual frames might be passed as byte arrays (e.g., JPEG or PNG encoded, or raw pixel data if decoded upstream, though less likely for Kafka transport).
*   **Expected Resolution/Frame Rate:**
    *   **Resolution:** Flexible, but common resolutions like 720p (1280x720) or 1080p (1920x1080) should be handled efficiently. The module will internally resize frames for the pose estimation model if necessary, as per model requirements.
    *   **Frame Rate:** Variable, ranging from 15 FPS to 60 FPS. The processing pipeline should aim to keep up with the incoming frame rate for real-time or near real-time applications. Timestamping is crucial for handling variable FPS.

## 3. Core Components & Logic

### 3.1. Video Consumer

*   **Technology:** Python Kafka client (e.g., `kafka-python` or `confluent-kafka-python`).
*   **Description:**
    *   Subscribes to the designated Kafka topic (`video_raw_frames`).
    *   Consumes messages containing video frames or frame data. Each message should ideally include metadata such as the original timestamp of the frame and the source ID.
    *   Operates as part of a consumer group for scalability, allowing multiple instances of this module to share the load.
    *   Handles message deserialization (e.g., from Avro, Protobuf, or JSON if structured messages are used; or raw bytes if frame data is directly pushed).

### 3.2. Frame Decoder & Pre-processor

*   **Technology:** OpenCV-Python (`cv2`), potentially FFmpeg bindings (e.g., `PyAV`) for more complex decoding scenarios or direct stream handling if applicable.
*   **Steps:**
    1.  **Decoding:** If frames are received in a compressed format (e.g., JPEG bytes within a Kafka message), decode them into a raw pixel format (e.g., BGR or RGB NumPy array). If RTSP stream segments are consumed, FFmpeg might be used to extract individual frames.
    2.  **Color Conversion:** MediaPipe Pose typically expects RGB images. If frames are decoded to BGR (common in OpenCV), convert them to RGB. `cv2.cvtColor(image, cv2.COLOR_BGR2RGB)`.
    3.  **Resizing (Optional but Recommended):** While MediaPipe models can handle various input sizes, resizing to a consistent dimension (e.g., 640x480 or model-specific optimal size) can improve performance and consistency. This step needs to be done carefully to maintain aspect ratio, potentially with padding. The resizing factor needs to be recorded if keypoint coordinates need to be scaled back to the original frame dimensions.
    4.  **Normalization:** Not typically required for MediaPipe Pose as it handles normalization internally.

### 3.3. Pose Estimation Engine

*   **Selected Model:** **MediaPipe Pose** (specifically, the model variant available in the Python MediaPipe library).
*   **Justification:**
    *   **Real-time Capability:** Designed for high-performance on-device ML, making it suitable for processing video streams.
    *   **Ease of Integration:** Provides a straightforward Python API.
    *   **Performance on Diverse Video:** Robust to variations in scale, pose, and lighting conditions.
    *   **Rich Output:** Offers a comprehensive set of 33 body landmarks (or more with newer model versions like BlazePose GHUM), including face, hands, and body, providing detailed information.
    *   **Cross-Platform:** While deployed as a Python service here, the underlying models are cross-platform.
*   **Key Output:**
    *   **Landmarks:** 33 3D landmarks (x, y, z) and a visibility score for each.
        *   `x`, `y`: Image coordinates, typically normalized to `[0.0, 1.0]` by the image width and height.
        *   `z`: Depth from the camera, with the origin at the approximate hip center. Also normalized.
        *   `visibility`: A value in `[0.0, 1.0]` indicating the likelihood of the landmark being visible and not occluded.
    *   **World Landmarks (Optional but useful):** 33 3D landmarks in world coordinates (meters). Requires camera parameters for accurate estimation if not provided by the model directly. MediaPipe Pose provides this.
    *   **Segmentation Mask (Optional):** MediaPipe Pose can also output a human segmentation mask, which could be useful for background subtraction or other analyses.
*   **Configuration (Python API example):**
    ```python
    import mediapipe as mp
    mp_pose = mp.solutions.pose

    pose = mp_pose.Pose(
        static_image_mode=False, # False for video streams
        model_complexity=1,      # 0, 1, or 2. Higher = more accuracy, slower.
        smooth_landmarks=True,   # Reduces jitter.
        enable_segmentation=False, # True to enable segmentation mask.
        smooth_segmentation=True,  # If segmentation is enabled.
        min_detection_confidence=0.5,
        min_tracking_confidence=0.5
    )
    ```
    *   `static_image_mode`: Set to `False` for video streams to enable tracking between frames.
    *   `model_complexity`: (0, 1, 2) - trades accuracy for inference speed. `1` is a good balance.
    *   `smooth_landmarks`: If `True`, applies filtering to reduce jitter in landmark positions across frames.
    *   `enable_segmentation`: Set to `True` if the segmentation mask is needed.
    *   `min_detection_confidence`: Minimum confidence value (`[0.0, 1.0]`) for the person detection to be considered successful.
    *   `min_tracking_confidence`: Minimum confidence value (`[0.0, 1.0]`) for the pose landmarks to be successfully tracked.

### 3.4. Timestamping Mechanism

*   **Description:**
    *   **Source of Truth:** The primary timestamp should ideally originate from the video capture device itself (e.g., camera frame generation time) or be injected as early as possible during the ingestion process. This timestamp should be part of the Kafka message payload.
    *   **Propagation:** This original timestamp must be carried through with the frame data.
    *   **Association:** When pose landmarks are extracted for a frame, they are associated with this original, precise timestamp.
    *   **Processing Timestamp:** The module may also log its own processing timestamp (when a frame was received by the module, when pose estimation finished) for performance monitoring, but the *data timestamp* must be the original frame timestamp.
    *   **NTP Synchronization:** Ensure all servers involved in the data pipeline (ingestion, Kafka brokers, processing nodes) are synchronized using NTP (Network Time Protocol) to maintain consistency if timestamps are ever generated or cross-referenced at different stages.
    *   **Precision:** Aim for millisecond precision (e.g., ISO 8601 format: `YYYY-MM-DDTHH:mm:ss.sssZ`).

### 3.5. Output Formatter

*   **Data Structure (JSON):**
    The output for each processed frame will be a JSON object.
    ```json
    {
      "source_id": "camera_001", // Identifier for the video source
      "timestamp_utc": "2023-10-27T10:30:05.123Z", // Original frame timestamp (ISO 8601 UTC)
      "frame_id": "optional_unique_frame_identifier_if_any", // e.g., sequence number from camera
      "processing_module_version": "1.0.0",
      "pose_model_name": "MediaPipe Pose",
      "pose_model_version": "0.10.7", // MediaPipe version or specific model version
      "pose_keypoints_2d_normalized": [ // Normalized to image dimensions
        {"id": 0, "name": "nose", "x": 0.501, "y": 0.234, "visibility": 0.99},
        {"id": 1, "name": "left_eye_inner", "x": 0.512, "y": 0.220, "visibility": 0.98},
        // ... (all 33 landmarks)
        {"id": 32, "name": "right_foot_index", "x": 0.750, "y": 0.850, "visibility": 0.92}
      ],
      "pose_keypoints_3d_world": [ // Optional: World coordinates in meters if available
        {"id": 0, "name": "nose", "x": 0.05, "y": -0.12, "z": -1.50, "visibility": 0.99},
        // ... (all 33 landmarks)
        {"id": 32, "name": "right_foot_index", "x": 0.25, "y": -0.80, "z": -1.20, "visibility": 0.92}
      ],
      "detected_persons_count": 1, // Number of persons for which poses were detected in this frame
      "raw_video_ref": "s3://bucket-name/path/to/original/video_segment_id_or_frame_id" // Optional reference to raw video stored in object storage
    }
    ```
    *(Note: `pose_keypoints_3d_world` and `raw_video_ref` are optional but highly recommended. Keypoint names should be consistent with MediaPipe Pose documentation).*

*   **Destination:**
    *   Kafka topic: `pose_estimation_data`
    *   Messages will be serialized (e.g., JSON strings, Avro, Protobuf) before publishing.

## 4. Error Handling

*   **Corrupted Frames/Segments:**
    *   **Detection:** OpenCV or FFmpeg might fail to decode a frame. MediaPipe might return an error or no results.
    *   **Strategy:** Log the error with frame metadata (source ID, timestamp). If a frame is undecodable, it should be skipped. Publish an error message to a dedicated `video_processing_error` topic if critical, or simply log and continue.
*   **Pose Detection Failure (No person detected or low confidence):**
    *   **Detection:** MediaPipe Pose returns no landmarks or landmarks with very low confidence scores.
    *   **Strategy:** This is not strictly an "error" but a valid outcome. The module should still publish an output message for that timestamp, perhaps with an empty `pose_keypoints` array or a `detected_persons_count: 0`, to signal that the frame was processed but no pose was found. This is important for the Data Synchronization & Fusion service.
*   **Kafka Connection Issues (Consumer/Producer):**
    *   **Detection:** Kafka client libraries will raise exceptions.
    *   **Strategy:** Implement retry mechanisms with exponential backoff for connecting to Kafka brokers. Log connection errors. If retries fail after a configured number of attempts, the service instance might need to be restarted or signal an alert. For producer errors, consider a local buffer or dead-letter queue (DLQ) for messages that cannot be sent immediately, with a separate process to retry sending from the DLQ.
*   **Resource Exhaustion (Memory/CPU):**
    *   **Detection:** Service becomes unresponsive, crashes, or logs relevant errors.
    *   **Strategy:** Implement proper resource management. Ensure the `model_complexity` and frame processing rate are appropriate for the allocated resources. Horizontal scaling (see below) is the primary way to handle high load. Implement health checks.
*   **Logging:**
    *   Comprehensive structured logging (e.g., JSON logs) should be implemented, including timestamps, module name, severity, and relevant context (e.g., frame ID, error message).

## 5. Scalability Considerations

*   **Horizontal Scaling:** The service is designed to be stateless regarding individual frame processing. Multiple instances of the Video Processing and Pose Estimation Module can be deployed.
*   **Kafka Consumer Groups:** By using Kafka consumer groups, multiple instances can subscribe to the `video_raw_frames` topic and automatically have partitions (and thus, the workload) distributed among them.
*   **Load Balancing:** If an HTTP interface were used (not primary here), a load balancer would distribute requests. For Kafka, the partitioning and consumer group mechanism handles load distribution.
*   **Resource Allocation:** Each instance should be provisioned with sufficient CPU/GPU (if MediaPipe GPU delegates are used, though CPU is common for server-side Python) and memory.
*   **Model Optimization:** `model_complexity` can be adjusted. For very high throughput scenarios, a lower complexity model might be chosen, or dedicated hardware (GPUs) might be required.

## 6. Key Dependencies

*   **Core Processing & ML:**
    *   `mediapipe`: For the pose estimation engine.
    *   `opencv-python`: For frame decoding, color conversion, and general image manipulation.
    *   `numpy`: For numerical operations, especially handling image data as arrays.
*   **Messaging:**
    *   `kafka-python` or `confluent-kafka-python`: For interacting with Apache Kafka.
*   **Serialization (Potentially):**
    *   `python-json-logger` (for structured logging)
    *   `avro` or `protobuf` (if these serialization formats are chosen for Kafka messages).
*   **Utilities:**
    *   `python-dotenv` (for configuration management via environment variables).
    *   `PyAV` (optional, for advanced FFmpeg bindings if needed).

---
This design document outlines the architecture and functionality of the Video Processing and Pose Estimation Module. Further refinements may be needed based on specific performance benchmarks and integration details within the broader platform.
