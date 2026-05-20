# KB PLAN Audit-OS V17.5 — Action-Katalog

- **Projekt:** KB PLAN Audit-OS
- **Zielversion:** V17.5
- **Datum:** 2026-05-20
- **Typ:** Action-Katalog / Funktionsschnitt
- **Zweck:** Katalog deterministischer oder systemischer Funktionen, die aus dem Prompt herausgezogen und als Actions / Flows modelliert werden sollen
- **Status:** v0.1 / Entwurf

---

## Action-Gruppen

### A) Start / Struktur / Ordner
- `check_base_folders`
- `apply_default_folder_structure`
- `validate_project_start_minimum`
- `classify_input_file`

### B) Datei- und Integritätsprüfung
- `verify_local_file_availability`
- `validate_file_set_completeness`
- `compare_source_vs_working_data`
- `detect_placeholder_values`
- `detect_residual_markers`

### C) Vorlagen- und Berichtslogik
- `scan_template_rest_blocks`
- `classify_template_family`
- `bind_template_to_pruefart`
- `generate_dynamic_object_blocks`
- `map_objects_to_report_sections`

### D) Layout / Sichtbarkeit / Medien
- `check_logo_visibility`
- `check_image_visibility_in_expected_section`
- `repair_logo_or_image_placement`
- `check_pdf_layout_visibility`

### E) Qualitäts- und Finalitätslogik
- `run_microtypography_scan`
- `run_finality_scan`
- `evaluate_word_finality_gate`
- `evaluate_shipping_gate`
- `evaluate_revision_gate`

### F) Abschluss / Produktion
- `generate_pdf_from_word`
- `generate_next_year_excel`
- `generate_manifest_md`
- `generate_manifest_json`
- `build_revision_zip`
- `write_self_reference_note`

### G) Cleanup / Lebenszyklus
- `assign_file_lifecycle_class`
- `set_auto_delete_date`
- `cleanup_temp_files`
- `report_cleanup_status`

---

## Priorität für V17.5

### Hoch
- `check_base_folders`
- `classify_input_file`
- `verify_local_file_availability`
- `scan_template_rest_blocks`
- `check_logo_visibility`
- `check_image_visibility_in_expected_section`
- `run_microtypography_scan`
- `evaluate_word_finality_gate`

### Mittel
- `generate_dynamic_object_blocks`
- `repair_logo_or_image_placement`
- `check_pdf_layout_visibility`
- `cleanup_temp_files`
