# Python Setup

Python runs data processing, evaluation scripts, and health metric analysis.

## Install

1. Install Python 3.11 or newer for your operating system.
2. Create and activate a virtual environment per engagement.
3. Install stage-required packages inside the virtual environment.

## Verify

Run `python --version` and `python -c "print('ok')"`.

## How the Workspace Uses It

Stages 03, 04, and 07 use Python for build scripting, test evaluation, and support health metrics. Prefer scripts stored inside the build package over ad hoc commands.
