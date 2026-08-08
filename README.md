# schema.json
WAAM PAPER 1: Machine‑Readable JSON Schema (FAIR‑Aligned)
\begin{verbatim}
{
  "exp_id": "string",
  "material": ["ER70S-6", "316LSi"],
  "voltage_V": "float",
  "wfs_mm_min": "float",
  "travel_speed_mm_min": "float",
  "ctwd_mm": "float",
  "plate_id": "string",
  "timestamp_utc": "datetime",
  "raw_scan_uri": "string",
  "raw_scan_sha256": "string",
  "height_available": "boolean",
  "width_available": "boolean",
  "qc_status": ["pass", "fail", "review"],
  "exclusion_reason": "string",
  "h_avg_core_mm": "float",
  "h_var_core_mm2": "float",
  "w_avg_core_mm": "float",
  "w_var_core_mm2": "float",
  "aspect_ratio": "float",
  "condition_id": "string",
  "fold_id": "integer",
  "model_version": "string",
  "prediction": "float",
  "residual": "float"
}
\end{verbatim}
