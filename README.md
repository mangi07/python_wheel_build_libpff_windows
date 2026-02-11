PST Email Analyzer — Prebuilt libpff-python Wheel (Windows)
This repository provides a prebuilt Windows wheel for libpff-python (the Python bindings for libpff / pypff) so you can use PST parsing in a Conda environment without installing MSVC or compiling anything locally.

Why a wheel? Building libpff-python from source on Windows usually requires Microsoft Visual C++ Build Tools. The prebuilt wheel removes that requirement for downstream users.


Contents

wheels/
Prebuilt Windows wheel(s), e.g.
libpff_python-20231205-cp314-cp314-win_amd64.whl
environment.yml (optional)
A Conda environment spec you can use to create a ready-to-go env.
(Your project files…)
Scripts such as main.py for your PST analysis.


Prerequisites

Windows (x64)
Conda (Miniconda/Anaconda) installed and available in your shell
Python version in your Conda env must match the wheel tag

Example wheel: libpff_python-20231205-**cp314-cp314**-win_amd64.whl → requires CPython 3.14 (64‑bit).


No compiler required — the .whl contains the compiled extension.


Option A — Create a new Conda env from environment.yml
If this repo includes an environment.yml:
Shell# From the repo rootconda env create -f environment.ymlconda activate venv   # or the name defined in environment.ymlShow more lines
Then install the wheel:
Shell# If the wheel is stored inside the repo (recommended path shown below)pip install wheels\libpff_python-20231205-cp314-cp314-win_amd64.whlShow more lines

If the wheel filename or Python version differs, adjust the command accordingly.


Option B — Create a new Conda env manually
If you prefer to create the environment yourself:
Shell# Create and activate a Python 3.14 environment (match your wheel's cp tag)conda create -n pst python=3.14 -yconda activate pst# Optional: useful toolsconda install pandas -y``Show more lines
Install the wheel:
Shellpip install wheels\libpff_python-20231205-cp314-cp314-win_amd64.whlShow more lines

Option C — Install from a published Release asset (if you publish wheels to Releases)
If you publish the wheel to GitHub Releases, you can install directly from the Release URL:
Shellpip install https://github.com/<org-or-user>/<repo>/releases/download/<tag>/libpff_python-20231205-cp314-cp314-win_amd64.whlShow more lines
(Replace <org-or-user>, <repo>, and <tag>.)

Verify the installation
After installing the wheel in your Conda environment, run:
Shellpython -c "import pypff; print('pypff OK')"Show more lines
Expected output:
pypff OK

You’re ready to parse PST files.

Using the analyzer (example)
If your repo also contains an analyzer script (e.g., main.py from earlier steps):
Shellpython main.py --pst "C:\path\to\export.pst" ^  --csv emails_analysis.csv ^  --json emails_analysis.json ^  --user your.name@hbcguam.net ^  --domain hbcguam.netShow more lines

PowerShell users: the caret ^ is for cmd. In PowerShell, place each parameter on one line or separate with backtick (`) or just a space on one line.


Matching wheel to Python versions (quick reference)

Wheel tag → Interpreter

cp311-…-win_amd64.whl → CPython 3.11 (64-bit)
cp312-…-win_amd64.whl → CPython 3.12 (64-bit)
cp314-…-win_amd64.whl → CPython 3.14 (64-bit)



If your Conda env uses a different Python version than the wheel, create an env with the matching version or build/obtain a wheel for that Python.

Recommended repository layout
.
├─ wheels/
│  └─ libpff_python-20231205-cp314-cp314-win_amd64.whl
├─ environment.yml       # optional convenience
├─ main.py               # your analyzer (optional)
└─ README.md

This keeps the binary separate and easy to reference.

Troubleshooting


“ERROR: libpff_python‑… .whl is not a supported wheel on this platform”
Your Python version or architecture doesn’t match the wheel (e.g., cp314 vs. your env’s python --version, or 32‑bit vs 64‑bit).
Fix: Create a Conda env with the matching Python version and (on Windows) use 64‑bit Python.


Conda env activates but pip installs to a different interpreter
Confirm python and pip belong to the same interpreter:
Shellpython -c "import sys; print(sys.executable)"pip --versionShow more lines
If needed, call python -m pip install <wheel> to force pip to use the active interpreter.


Artifact management
If you plan to replace wheels frequently, consider publishing wheels as GitHub Release assets to avoid repository bloat. The project can still reference a specific Release asset link in documentation or automation.



Security & integrity (optional)
For stricter environments, you can record a checksum:
Shell# From repo rootcertutil -hashfile wheels\libpff_python-20231205-cp314-cp314-win_amd64.whl SHA256Show more lines
Store the resulting hash in your README or a SHA256SUMS file so users can verify they have the exact wheel you published.

Notes

This wheel is intended for Windows x64 and CPython (not PyPy).
If you ever need to rebuild the wheel, use a Windows runner (e.g., GitHub Actions windows-latest) and MSVC toolchain to produce a cpXXX‑win_amd64.whl.
After installing the wheel, no compiler is required to run the analyzer or import pypff in your environment.


License / Acknowledgments

libpff/pypff are part of the libyal project by Joachim Metz.
This repository only distributes a prebuilt Python wheel of the bindings for convenience and does not modify upstream code.
See upstream project for license details.


