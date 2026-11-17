## Safety Pass API for ERP/CRM Integrations

### Purpose and Context

This document describes the API defined in [OpenAPI contract](https://github.com/suva-ch/prevention-api/blob/main/sicherheitspass-api.yaml).

The API is intended for companies that do *not* primarily manage their employees through the mySuva customer portal, but through their own ERP/CRM. The goal is structured data exchange with the Digital Safety Pass (DSP).

### What Is the Digital Safety Pass?

The Digital Safety Pass is an online service that allows companies to manage and document employee instructions, training, and certifications.

Based on publicly available mySuva information:

- The service supports instruction, documentation, and training of employees.
- Employees must grant companies read access to their DSP.
- Companies gain an overview of valid, missing, and expired certifications.
- Companies can upload ID cards and certificates to their employee’s DSP and delete the documents they have uploaded.
- Instructions can be assigned and tracked on-site or online.

### Target Audience of This API

- Companies looking to integrate DSP data directly into their existing ERP/CRM systems.
- Integration teams synchronizing approvals, instructions, ID cards, and DSP.
- Systems requiring documented processes for training records, certifications, and compliance.

### Technical Key Facts

- OpenAPI version: `3.1.0`
- Production base URL: `https://api.suva.ch/safety-pass`
- Staging base URL: `https://apitest.suva.ch/safety-pass`
- Security: Bearer token (`ApiKeyAuth`, HTTP Bearer)
- Language: Multilingual content through `Accept-Language` header (`DE`, `FR`, `IT`, `PT`)

### API Domains (Functional Overview)

#### 1) Safety Passes

- `GET /v1/partner/{partnerNr}/sicherheitspaesse`  
  Searches safety passes using filters such as `ahvNr`, `vorname`, `nachname`, `geburtsdatum`.
- `GET /v1/partner/{partnerNr}/sicherheitspaesse/{id}`  
  Returns detailed data for a safety pass.
- `POST /v1/partner/{partnerNr}/sicherheitspaesse/massenupload`  
  Validates and stores multiple employees/safety passes in one step.

#### 2) Approvals (Access Rights Company <-> Employee)

- `GET /v1/partner/{partnerNr}/freigaben`  
  Lists managed safety passes including approval status.
- `POST /v1/partner/{partnerNr}/freigaben`  
  Creates an approval (status OFFEN).
- `DELETE /v1/partner/{partnerNr}/freigaben/{id}`  
  Deletes an approval.

#### 3) Instructions and Instruction Executions

- `GET /v1/partner/{partnerNr}/instruktionen`  
  Lists available instructions (filter + paging).
- `POST /v1/partner/{partnerNr}/instruktionen`  
  Creates a custom instruction (optionally with documents via multipart upload).
- `GET /v1/partner/{partnerNr}/instruktionen/{id}`  
  Returns instruction details.
- `PUT /v1/partner/{partnerNr}/instruktionen/{id}/deaktivieren`  
  Deactivates a custom instruction.
- `GET /v1/partner/{partnerNr}/sicherheitspaesse/{sicherheitspassId}/instruktiondurchfuehrungen`  
  Lists executions for a safety pass.
- `GET /v1/partner/{partnerNr}/sicherheitspaesse/{sicherheitspassId}/instruktiondurchfuehrungen/{id}`  
  Returns details of an execution.
- `POST /v1/partner/{partnerNr}/sicherheitspaesse/instruktiondurchfuehrungen`  
  Creates executions for lists of safety passes and instructions.

#### 4) ID Cards and ID Card Documents

- `GET /v1/partner/{partnerNr}/sicherheitspaesse/{sicherheitspassId}/ausweisarten`  
  Returns available ID card types.
- `GET /v1/partner/{partnerNr}/sicherheitspaesse/{sicherheitspassId}/ausweise`  
  Lists ID cards of a safety pass.
- `POST /v1/partner/{partnerNr}/sicherheitspaesse/{sicherheitspassId}/ausweise`  
  Creates an ID card (optionally with documents via multipart upload).
- `GET /v1/partner/{partnerNr}/sicherheitspaesse/{sicherheitspassId}/ausweise/{id}`  
  Returns an ID card.
- `DELETE /v1/partner/{partnerNr}/sicherheitspaesse/{sicherheitspassId}/ausweise/{id}`  
  Deletes an ID card.
- `GET /v1/partner/{partnerNr}/sicherheitspaesse/{sicherheitspassId}/ausweise/{ausweisId}/dokumente/{id}`  
  Downloads an ID card document.

#### 5) Additional Resources

- `GET /v1/partner/{partnerNr}/sicherheitspaesse/{sicherheitspassId}/profilbild`  
  Downloads the profile image.
- `GET /v1/partner/{partnerNr}/instruktionen/{instruktionId}/dokumente/{id}`  
  Downloads an instruction document.
- `GET /v1/partner/{partnerNr}/instruktionen/jobprofile`  
  Lists job profiles.

### Typical B2B Integration Flow

1. Company authenticates using a bearer token.
2. ERP/CRM synchronizes safety passes and approvals.
3. Open approvals are created/tracked (`freigaben`).
4. Instructions are read or created as custom content.
5. Instruction executions are created for target groups.
6. Certifications/ID cards including documents are maintained as needed.

### Important Data Objects and Fields

- Identification: `partnerNr` (tenant/company), `UUID` IDs, `AhvNr` (validated format)
- Person: `vorname`, `nachname`, `geburtsdatum`, `sprache`, communication channel
- Approval: `FreigabeStatusEnumDto` (`ERTEILT`, `OFFEN`)
- Instructions: type, owner, visibility, validity, languages, status
- ID cards: card type, category, validity dates, document metadata

### Error Handling

Standard responses:

- `400` Bad Request (business/validation errors)
- `401` Unauthorized (invalid/missing authentication)
- `403` Forbidden (missing authorization)
- `404` Not Found (resource not found)
- `500` Internal Server Error

Error payload is returned as an `Error` object containing:

- `httpStatusCode`
- `meldungsCode`
- `meldungsId`
- `message`

### Data Protection and Access

- Access is partner-scoped via `partnerNr`.
- Approvals control permitted read access to employee data.
- Documents/binary data are delivered via dedicated download endpoints.

### References

- [OpenAPI contract](https://github.com/suva-ch/prevention-api/blob/main/sicherheitspass-api.yaml)
- [Swagger UI](https://suva-ch.github.io/prevention-api-docs/ui/sicherheitspass-api.html)
- [Public domain information (mySuva)](https://www.suva.ch/de-ch/ueber-uns/services/kundenportal-mysuva/online-services-praevention/sicherheitspaesse)

