# Janus visual language

Martín Nicolás Sánchez Morales designed Janus PictoPaleta Visual to communicate ideas and used it at IMB Institute. This directory contains the complete 34-symbol JPV v1.0 catalog. The examples show the governance gap and a narrower missing-record case.

[Browse the visual catalog](catalog.html) · [Governance gap](governance-gap.html) · [Missing-record example](audit-gap.html) · [Read the versioned catalog](catalog.json)

## Reading a diagram

- **Shape identifies the concept.** Use the same pictogram when the concept has the same meaning.
- **Color shows the function in context.** Use the palette in the catalog. Keep the label readable in grayscale.
- **The label states the meaning.** Use plain language for the reader and retain the pictogram ID in source metadata.
- **Words on arrows explain the relationship.** A concept map uses phrases such as “sets the criterion” or “supplies records.” In a process diagram, arrows follow what happens during the procedure.


## Examples

The governance-gap illustration asks whether a recorded operation that requires explicit human accountability can be traced to the decision that authorized it. It follows the thesis in *The Missing Decision Layer* v1.1, “Why Systems Are Not Reconstructible.” The missing-record illustration compares an expectation with the consulted records.

| Example role | IMB label | Pictogram ID |
| --- | --- | --- |
| What should have been recorded | Criterio | `JPV-REG-CRI-001` |
| Records consulted within scope | Registro | `JPV-DOC-REG-001` |
| Expected record compared with the records consulted | Comparación | `JPV-ACT-COM-001` |
| Expected record absent within the consulted scope | Faltante | `JPV-EST-FAL-001` |

The example assumes a recorded, applicable and due expectation and consultation of the required sources. Whether an observed gap qualifies as omission evidence (`E−`) depends on the evidence and the conditions in Core Lite. The pictogram marks what the diagram illustrates.

## Provenance

The technical source snapshot for the 34 SVGs is preserved in the IMB working repository. The source notes document image generation under Martín's visual direction, local vectorization, and optical adjustments. The catalog records the classes, meanings, limitations, source-relative paths and SHA-256 digests. File hashes identify the source snapshot. The IMB review record reports technical validation of all 34 SVGs at 41 px on light and dark backgrounds. It records approval of 30 SVGs and pending optical review of Auditor, Evidencia, Hallazgo and Conclusión.

## License

The files in this directory are available under the [MIT License](LICENSE). The source reference images and IMB course materials are outside this distribution.
