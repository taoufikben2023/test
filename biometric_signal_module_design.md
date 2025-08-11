# Biometric Signal Analysis Module: Detailed Design

## 1. Module Overview

The Biometric Signal Analysis Module is responsible for processing raw data streams from various biometric sensors (e.g., EMG, ECG, EDA, RESP). Its core functions include consuming raw signal data, performing necessary preprocessing (filtering, artifact removal), extracting meaningful physiological features, and then publishing these structured features with precise timestamps for downstream synchronization, storage, and advanced analysis within the Multi-Source Analysis Platform. This module converts raw physiological measurements into quantifiable metrics.

## 2. Input

*   **Source:**
    *   Dedicated Kafka topics for different types of raw biometric signals. Examples:
        *   `biometric_emg_raw`
        *   `biometric_ecg_raw`
        *   `biometric_eda_raw`
        *   `biometric_resp_raw`
*   **Data Format:**
    *   JSON is preferred for flexibility and ease of use, but a compact binary format (e.g., Avro, Protobuf) could be used for high-throughput signals to reduce overhead.
    *   Each message should contain:
        *   `sensor_id`: A unique identifier for the source sensor.
        *   `signal_type`: E.g., "EMG", "ECG".
        *   `timestamps`: An array of precise UTC timestamps for each sample, or a `start_timestamp_utc` and `sampling_rate_hz` from which individual sample timestamps can be derived.
        *   `samples`: An array (or arrays for multi-channel sensors) of sensor readings (e.g., voltage for EMG/ECG, skin conductance for EDA).
        *   `sequence_number`: Optional, for verifying data integrity.
    *   Example JSON message structure for a single-channel signal:
      ```json
      {
        "sensor_id": "emg_bicep_left_001",
        "signal_type": "EMG",
        "start_timestamp_utc": "2023-10-28T14:20:05.123Z",
        "sampling_rate_hz": 1000,
        "samples": [0.1, 0.12, 0.11, -0.05, ...], // Array of floats or integers
        "unit": "mV" // Optional unit information
      }
      ```
*   **Expected Sampling Rates (General Guidelines):**
    *   **EMG:** 500 Hz - 2000 Hz (or higher for detailed analysis).
    *   **ECG:** 250 Hz - 1000 Hz.
    *   **EDA (GSR):** 1 Hz - 32 Hz.
    *   **RESP (Respiration):** 10 Hz - 50 Hz.
    The module should be configurable to handle variations.

## 3. Core Components & Logic

### 3.1. Biometric Data Consumer

*   **Technology:** Python Kafka client (e.g., `kafka-python` or `confluent-kafka-python`).
*   **Description:**
    *   Subscribes to one or more biometric Kafka topics (e.g., `biometric_emg_raw`, `biometric_ecg_raw`). A single service instance might handle multiple signal types, or dedicated instances per signal type could be deployed.
    *   Consumes messages containing raw biometric signal segments and associated metadata.
    *   Operates within a consumer group to allow for scalable processing across multiple instances.
    *   Handles message deserialization (JSON, Avro, Protobuf, etc.).

### 3.2. Signal Preprocessor

*   **Technologies:** SciPy (`scipy.signal`), NeuroKit2, BioSPPy, NumPy. Custom filter implementations if needed.
*   **Common Steps (applied selectively based on `signal_type`):**
    1.  **Signal Loading & Resampling (if necessary):**
        *   Convert incoming sample arrays into NumPy arrays for numerical processing.
        *   Resample signals if the incoming sampling rate is too high for certain features or needs standardization (e.g., using `scipy.signal.resample`). This should be done with caution to avoid aliasing or loss of information.
    2.  **Noise Filtering:**
        *   **EMG:**
            *   Bandpass filter (e.g., 20-450 Hz using Butterworth or Chebyshev filter from `scipy.signal.butter` and `scipy.signal.filtfilt` for zero-phase distortion).
            *   Notch filter (50/60 Hz) to remove powerline interference if present.
        *   **ECG:**
            *   Baseline wander removal (e.g., high-pass filter with a very low cutoff ~0.5 Hz, or morphological filtering).
            *   Bandpass filter (e.g., 0.5-40 Hz or 0.5-150 Hz depending on desired features like QRS complex vs. P/T waves).
            *   Powerline noise filtering if necessary.
        *   **EDA:** Smoothing filters (e.g., moving average, Gaussian filter) to reduce high-frequency noise.
        *   **RESP:** Bandpass filtering (e.g., 0.05-2 Hz) to isolate respiratory frequencies.
    3.  **Artifact Removal/Correction (Advanced):**
        *   **Motion Artifacts (general):** Techniques like Independent Component Analysis (ICA) or template subtraction could be explored for severe cases, but are computationally intensive. Simpler methods include signal quality indexing and rejecting segments with high artifact content.
        *   **ECG:** Algorithms for detecting and potentially correcting ectopic beats if HRV analysis is critical. NeuroKit2 provides some tools for this.
    4.  **Segmentation:**
        *   Divide continuous signals into fixed-size (e.g., 1-5 seconds) or event-based windows for feature extraction.
        *   Overlapping windows can be used to provide smoother feature time series.
        *   The start and end timestamps of each segment must be precisely recorded.

### 3.3. Feature Extraction Engine

#### EMG (Electromyography)

*   **Libraries:** `pyEMG` (if suitable and maintained), `SciPy.signal`, `NumPy`, custom functions.
*   **Time-domain features (per segment):**
    *   **Root Mean Square (RMS):** `sqrt(mean(signal^2))` - Indicates signal amplitude/intensity.
    *   **Integrated EMG (IEMG):** `sum(abs(signal))` - Total muscle activity.
    *   **Zero Crossings (ZC):** Number of times the signal crosses the zero baseline (after mean centering).
    *   **Waveform Length (WL):** Sum of absolute differences between consecutive samples - related to signal complexity.
    *   **Mean Absolute Value (MAV):** `mean(abs(signal))`.
*   **Frequency-domain features (per segment, using FFT from `scipy.fft`):**
    *   **Mean Power Frequency (MPF):** Average frequency of the power spectrum.
    *   **Median Frequency (MDF):** Frequency that divides the power spectrum into two equal halves.
    *   **Peak Frequency (PKF):** Frequency at which the highest power is observed.
    *   **Total Power:** Sum of power in the spectrum.

#### ECG (Electrocardiography)

*   **Libraries:** `NeuroKit2`, `BioSPPy`, `pyHRV`, `SciPy.signal`.
*   **Core Steps & Features (per segment or over longer windows for HRV):**
    1.  **R-peak Detection:**
        *   Crucial first step. Algorithms like Pan-Tompkins or those provided by NeuroKit2 (`nk.ecg_peaks()`) or BioSPPy.
        *   Output: Timestamps or indices of R-peaks.
    2.  **Heart Rate (HR):**
        *   Calculated from RR-intervals (time between successive R-peaks).
        *   Instantaneous HR: `60 / RR_interval_seconds`.
        *   Average HR over a segment.
    3.  **Heart Rate Variability (HRV) Parameters:**
        *   **Time-domain (from RR-intervals):**
            *   **SDNN (Standard Deviation of NN intervals):** Overall HRV.
            *   **RMSSD (Root Mean Square of Successive Differences):** Short-term HRV, reflects parasympathetic activity.
            *   **pNN50:** Percentage of successive RR-intervals differing by more than 50ms.
        *   **Frequency-domain (from PSD of RR-interval time series):**
            *   **VLF (Very Low Frequency):** Power in the 0.003-0.04 Hz band.
            *   **LF (Low Frequency):** Power in the 0.04-0.15 Hz band - reflects sympathetic and parasympathetic activity.
            *   **HF (High Frequency):** Power in the 0.15-0.4 Hz band - reflects parasympathetic (vagal) activity.
            *   **LF/HF Ratio:** Balance between sympathetic and parasympathetic activity.
    4.  **Signal Quality Assessment:** NeuroKit2 provides functions to assess ECG signal quality, which is important before trusting HRV features.

#### General approach for other signals (e.g., EDA, RESP)

*   **EDA (Electrodermal Activity):**
    *   **Preprocessing:** Filtering, decomposition into tonic (Skin Conductance Level - SCL) and phasic (Skin Conductance Responses - SCRs) components using methods like `cvxEDA` (available in some Python adaptations) or those in BioSPPy/NeuroKit2.
    *   **Features:**
        *   Mean SCL.
        *   Number of SCRs, mean SCR amplitude, mean SCR rise time.
        *   Statistical measures of the raw EDA signal.
*   **RESP (Respiration):**
    *   **Preprocessing:** Filtering, peak/valley detection to identify breaths.
    *   **Features:**
        *   Respiration Rate (breaths per minute).
        *   Inhalation/Exhalation duration.
        *   Tidal Volume proxies (if calibrated or using certain sensor types).
        *   Respiratory Sinus Arrhythmia (RSA) when analyzed in conjunction with ECG.

### 3.4. Timestamping Mechanism

*   **Description:**
    *   **Segment Timestamps:** Each extracted feature set must be associated with the precise start and end timestamps of the signal segment from which it was derived. These timestamps originate from the `start_timestamp_utc` and `sampling_rate_hz` (or individual sample timestamps) in the input message.
    *   **Sample-Level Accuracy:** If features are event-based (like R-peaks), their exact timestamps should be preserved.
    *   **Synchronization:** Using UTC for all timestamps is critical for later synchronization with other data sources.
    *   **Kafka Message Timestamp:** While Kafka messages have their own timestamps, the physiological signal's original capture time is paramount. The module should prioritize the timestamp provided in the data payload.

### 3.5. Output Formatter

*   **Data Structure (JSON):**
    A flexible JSON structure to accommodate various feature sets.
    ```json
    {
      "source_id": "emg_bicep_left_001", // From input message
      "signal_type": "EMG", // From input message or determined by topic
      "timestamp_utc_segment_start": "2023-10-28T14:20:05.123Z", // Derived from original data
      "timestamp_utc_segment_end": "2023-10-28T14:20:06.122Z",   // Derived (start + segment duration)
      "segment_duration_ms": 1000,
      "processing_module_version": "1.0.0",
      "signal_quality": { // Optional, based on quality assessment
        "metric_name": "SNR_dB", // Example
        "value": 25.5,
        "assessment": "good" // e.g., "good", "fair", "poor", "unusable"
      },
      "features": {
        // EMG example
        "rms": 0.15,
        "mav": 0.12,
        "zc": 150,
        "mdf": 75.3,
        "mpf": 68.1,
        // ECG example (could be a separate message or nested if appropriate)
        // "hr_bpm": 65.5,
        // "sdnn_ms": 55.2,
        // "rmssd_ms": 30.1,
        // "lf_hf_ratio": 1.5
      },
      "raw_data_ref": "s3://bucket-name/path/to/original/raw_segment_id" // Optional reference
    }
    ```
*   **Destination:**
    *   Kafka topic: `biometric_features_data`
    *   Messages will be serialized (e.g., JSON strings, Avro, Protobuf). It might be beneficial to have separate topics for different feature types if their consumers are distinct (e.g., `emg_features`, `ecg_features`).

## 4. Error Handling

*   **Noisy/Unusable Signal Segments:**
    *   **Detection:** Signal quality assessment algorithms (e.g., SNR calculation, outlier detection). Some libraries (NeuroKit2) provide quality indicators.
    *   **Strategy:** Log the issue with segment metadata. If quality is below a threshold, either:
        *   Do not compute features for that segment.
        *   Compute features but include a "quality" field in the output marking it as unreliable.
        *   Send the problematic raw segment data to a separate "quarantine" topic/storage for later inspection.
*   **Algorithm Failures (e.g., R-peak detection fails, FFT fails):**
    *   **Detection:** Exceptions raised by processing libraries.
    *   **Strategy:** Log the error with details (segment ID, signal type, error message, stack trace). Skip processing for that specific segment/feature. Increment error counters for monitoring.
*   **Missing or Corrupted Data in Input Message:**
    *   **Detection:** Validation checks after deserialization (e.g., missing `samples` array, invalid `sampling_rate`).
    *   **Strategy:** Log the error. Move the malformed message to a Dead-Letter Queue (DLQ) for investigation.
*   **Kafka Connection Issues:**
    *   **Strategy:** Similar to the Video Processing Module: retry mechanisms with exponential backoff, logging, and potential alerts/restarts if persistent.
*   **Logging:** Comprehensive structured logging (JSON) with context (sensor ID, signal type, segment timestamps).

## 5. Scalability Considerations

*   **Horizontal Scaling:** The module should be designed to be stateless concerning individual signal segments. Multiple instances can be deployed.
*   **Kafka Consumer Groups:** Utilize consumer groups to distribute the load from input biometric topics among instances.
*   **Signal-Specific Instances:** Consider deploying separate sets of instances for computationally intensive signals (e.g., complex HRV analysis from ECG) versus simpler signals, allowing for tailored resource allocation.
*   **Parallel Processing within an Instance:** For multi-channel sensors or if a single instance processes multiple signal types, internal parallelization (e.g., using `multiprocessing` or `asyncio` for I/O bound tasks) can be explored, carefully managing Python's GIL.
*   **Efficient Libraries:** Rely on optimized libraries like NumPy, SciPy, and specialized C-backed components within NeuroKit2/BioSPPy for performance.

## 6. Key Dependencies

*   **Core Signal Processing & Numerics:**
    *   `numpy`: Fundamental for numerical data.
    *   `scipy`: For filtering, spectral analysis (FFT), and other signal processing utilities.
*   **Biometric Specific Libraries:**
    *   `NeuroKit2`: Comprehensive library for ECG, EDA, RESP, EMG processing and feature extraction.
    *   `BioSPPy`: Another versatile biosignal processing library.
    *   `pyEMG`: (If chosen and suitable) For EMG-specific features.
    *   `pyHRV`: (If chosen) For detailed HRV analysis.
*   **Messaging:**
    *   `kafka-python` or `confluent-kafka-python`: For Kafka communication.
*   **Serialization/Logging (Potentially):**
    *   `python-json-logger` (for structured logging).
    *   `avro` or `protobuf` (if used for Kafka messages).
*   **Utilities:**
    *   `python-dotenv`: For configuration.

---
This design document details the Biometric Signal Analysis Module. Implementation will require careful selection and tuning of algorithms and parameters based on specific sensor characteristics and analytical goals.
