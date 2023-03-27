Following modality codes can get used (based on the value of `Modality (0008,0060)` in series) as a Code in the _eventCodeList_ of _DocumentEntry_ of Manifest KOS Document exported to XDS Repository if [XDS Exporter Properties](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Exporter-Properties#xds-exporter) 
configurations' - `DocumentEntry.includeModalityCodes` is set to `true`.

| Modality (0008,0060) | Codes |
| --- | --- |
| [AR](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_AR) | `("AR", "DCM", null, "Autorefraction")` |
| [BMD](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_BMD) | `("BMD", "DCM", null, "Bone Mineral Densitometry")` |
| [BDUS](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_BDUS) | `("BDUS", "DCM", null, "Ultrasound Bone Densitometry")` |
| [EPS](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_BMD) | `("EPS", "DCM", null, "Cardiac Electrophysiology")` |
| [CR](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_CR) | `("CR", "DCM", null, "Computed Radiography")` |
| [CT](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_CT) | `("CT", "DCM", null, "Computed Tomography")` |
| [DX](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_DX) | `("DX", "DCM", null, "Digital Radiography")` |
| [ECG](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_ECG) | `("ECG", "DCM", null, "Electrocardiography")` |
| [ES](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_ES) | `("ES", "DCM", null, "Endoscopy")` |
| [XC](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_XC) | `("XC", "DCM", null, "External-camera Photography")` |
| [GM](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_ECG) | `("GM", "DCM", null, "General Microscopy")` |
| [HD](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_HD) | `("HD", "DCM", null, "Hemodynamic Waveform")` |
| [IO](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_IO) | `("IO", "DCM", null, "Intra-oral Radiography")` |
| [IVOCT](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_IVOCT) | `("IVOCT", "DCM", null, "Intravascular Optical Coherence Tomography")` |
| [IVUS](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_IVUS) | `("IVUS", "DCM", null, "Intravascular Ultrasound")` |
| [KER](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_KER) | `("KER", "DCM", null, "Keratometry")` |
| [LEN](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_LEN) | `("LEN", "DCM", null, "Lensometry")` |
| [MR](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_MR) | `("MR", "DCM", null, "Magnetic Resonance")` |
| [MG](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_MG) | `("MG", "DCM", null, "Mammography")` |
| [NM](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_NM) | `("NM", "DCM", null, "Nuclear Medicine")` |
| [OAM](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_OAM) | `("OAM", "DCM", null, "Ophthalmic Axial Measurements")` |
| [OCT](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_OCT) | `("OCT", "DCM", null, "Optical Coherence Tomography")` |
| [OPM](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_OPM) | `("OPM", "DCM", null, "Ophthalmic Mapping")` |
| [OP](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_OP) | `("OP", "DCM", null, "Ophthalmic Photography")` |
| [OPR](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_OPR) | `("OPR", "DCM", null, "Ophthalmic Refraction")` |
| [OPT](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_OPT) | `("OPT", "DCM", null, "Ophthalmic Tomography")` |
| [OPV](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_OPV) | `("OPV", "DCM", null, "Ophthalmic Visual Field")` |
| [OSS](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_OSS) | `("OSS", "DCM", null, "Optical Surface Scanner")` |
| [PX](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_PX) | `("PX", "DCM", null, "Panoramic X-Ray")` |
| [PT](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_PT) | `("PT", "DCM", null, "Positron emission tomography")` |
| [RF](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_RF) | `("RF", "DCM", null, "Radiofluoroscopy")` |
| [RG](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_RG) | `("RG", "DCM", null, "Radiographic imaging")` |
| [SM](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_SM) | `("SM", "DCM", null, "Slide Microscopy")` |
| [SRF](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_SRF) | `("SRF", "DCM", null, "Subjective Refraction")` |
| [US](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_US) | `("US", "DCM", null, "Ultrasound")` |
| [VA](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_VA) | `("VA", "DCM", null, "Visual Acuity")` |
| [XA](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#DCM_XA) | `("XA", "DCM", null, "X-Ray Angiography")` |

References :
- Meanings of various acquisition devices can be found in [DICOM Controlled Terminology Definitions](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#chapter_D)
- List of [Acquisition Modality and Codes](https://dicom.nema.org/medical/dicom/current/output/html/part16.html#sect_CID_29)