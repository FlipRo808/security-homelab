# Lab 06: Healthcare Imaging Security (DICOM)

**Status:** Planned

## Goal
Run Orthanc, an open-source DICOM (medical imaging) server, in Docker with synthetic test images. Assess its default configuration and harden it.

Why this lab: I work in a cardiac cath lab, where imaging systems are part of every procedure. Medical imaging servers are often exposed with weak defaults, and protecting patient data (HIPAA) depends on getting this right.

## Planned Topics
- How DICOM works and where it's exposed (DICOM port, web UI)
- Default credentials and unauthenticated access
- Enabling authentication and TLS
- Network segmentation for imaging systems
- Only synthetic or public test images, never real patient data
