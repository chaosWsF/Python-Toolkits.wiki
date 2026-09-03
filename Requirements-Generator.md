Scripts to maintain a unified `requirements.txt` from Conda and platform-specific dependencies.

## Prerequisites
- Python 3.10+
- Install dependencies:
  ```bash
  pip install pyyaml packaging
  ```

## Clean Requirements
Converts Conda file URIs (e.g., `bidict @ file://...`) in `requirements.txt` to versioned entries using `environment.yml`.

- **Run**:
  ```bash
  conda env export > environment.yml
  pip freeze > requirements.txt
  python clean_requirements.py
  mv requirements_clean.txt requirements.txt
  ```
- **Output**: `bidict==0.23.1` instead of file URIs.

## Merge Requirements
Merges `requirements_win11.txt` and `requirements_macos.txt` into a single `requirements.txt`, using the latest version for conflicts.

- **Run**:
  ```bash
  python merge_requirements.py
  ```
- **Example**:
  - Input: `numpy==1.26.4` (Win11), `numpy==1.27.0` (macOS).
  - Output: `numpy==1.27.0` with a warning.

## Notes
- Test `requirements.txt` after merging:
  ```bash
  pip install -r requirements.txt
  ```
- Edit manually if a version causes compatibility issues.
