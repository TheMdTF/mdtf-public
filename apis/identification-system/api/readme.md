# The Maryland Test Facility Identification System Interface

> Version 1.0.0

Application Programming Interface for receiving identification system requests from the MdTF Backend. Identification systems maintain an enrollment gallery of biometric references and perform searches against that gallery. Each service instance holds exactly one gallery at a time.

- License: [IDSL API License](https://raw.githubusercontent.com/TheMdTF/mdtf-public/master/LICENSE.md)
- Contact: The MdTF <rally@mdtf.org> https://mdtf.org
- Server: http://localhost:8080/


## Path Table

| Method | Path | Description |
| --- | --- | --- |
| POST | [/v1/enroll](#postv1enroll) | Enroll a reference image for a subject into the enrollment gallery. |
| POST | [/v1/search](#postv1search) | Search the gallery with a biometric probe and return a biometric candidate list. |
| GET | [/v1/gallery](#getv1gallery) | Returns the contents of the current enrollment gallery. |
| DELETE | [/v1/gallery](#deletev1gallery) | Delete every enrolled biometric reference from the gallery. |
| GET | [/v1/info](#getv1info) | Returns basic information for the algorithm. |

## Reference Table

| Name | Path | Description |
| --- | --- | --- |
| Image | [#/components/schemas/Image](#componentsschemasimage) | Data transfer object for an image. |
| EnrollmentRequest | [#/components/schemas/EnrollmentRequest](#componentsschemasenrollmentrequest) | A request to enroll a single image, from which the algorithm creates one biometric reference<br>in the enrollment gallery. A subject may be enrolled with multiple biometric references by<br>submitting separate requests with the same SubjectId and distinct ImageIds. The pair<br>(SubjectId, ImageId) uniquely identifies a single enrolled biometric reference within the<br>gallery. Enrolling a (SubjectId, ImageId) pair that already exists in the gallery MUST<br>replace the existing biometric reference. |
| Candidate | [#/components/schemas/Candidate](#componentsschemascandidate) | A single candidate returned from a search. Each candidate represents one enrolled subject,<br>carries the subject's similarity score, and identifies the biometric reference most<br>responsible for that score. |
| SearchRequest | [#/components/schemas/SearchRequest](#componentsschemassearchrequest) | A request to search the enrollment gallery for the candidates whose similarity scores<br>against the biometric probe are highest. |
| SearchResult | [#/components/schemas/SearchResult](#componentsschemassearchresult) | The result of a search against the enrollment gallery. Candidates are ordered from most to<br>least similar to the probe. |
| GalleryInfo | [#/components/schemas/GalleryInfo](#componentsschemasgalleryinfo) | A description of the current contents of the enrollment gallery. The service holds a single<br>gallery, and this object lets the caller verify that the gallery loaded is the intended one:<br>compare the counts, the list of enrolled references, or the ContentDigest against the<br>expected gallery. |
| GalleryEntry | [#/components/schemas/GalleryEntry](#componentsschemasgalleryentry) | One enrolled biometric reference. |
| IdentificationThreshold | [#/components/schemas/IdentificationThreshold](#componentsschemasidentificationthreshold) | A vendor-defined threshold for positive identification at one FPIR, for one gallery size. |
| Info | [#/components/schemas/Info](#componentsschemasinfo) | Basic information describing the algorithm. |
| RequestError | [#/components/schemas/RequestError](#componentsschemasrequesterror) | Relevant and concise diagnostic information in the event of a client side error (e.g.<br>malformed requests, or invalid image encoding). |
| ServerError | [#/components/schemas/ServerError](#componentsschemasservererror) | Relevant and concise diagnostic information in the event of a server side error (e.g.<br>invalid license, out of memory, or an unexpected internal failure). |
| enrollment_request | [#/components/requestBodies/enrollment_request](#componentsrequestbodiesenrollment_request) | A biometric reference image, with the SubjectId and ImageId under which it is to be<br>enrolled. |
| search_request | [#/components/requestBodies/search_request](#componentsrequestbodiessearch_request) | A probe biometric image and search parameters for a search of the gallery. |
| infoResponse | [#/components/responses/infoResponse](#componentsresponsesinforesponse) | info response object |
| enrollResponse | [#/components/responses/enrollResponse](#componentsresponsesenrollresponse) | Successful enrollment. A biometric reference has been added to, or replaced in, the gallery. No response body is returned. |
| searchResponse | [#/components/responses/searchResponse](#componentsresponsessearchresponse) | Successful search. |
| galleryInfoResponse | [#/components/responses/galleryInfoResponse](#componentsresponsesgalleryinforesponse) | Successful gallery query. |
| galleryDeleteResponse | [#/components/responses/galleryDeleteResponse](#componentsresponsesgallerydeleteresponse) | Successful deletion. The gallery is empty. No response body is returned. |
| BadRequest | [#/components/responses/BadRequest](#componentsresponsesbadrequest) | Bad Request |
| InternalServerError | [#/components/responses/InternalServerError](#componentsresponsesinternalservererror) | Internal Server Error |

## Path Details

***

### [POST]/v1/enroll

- Summary  
  Enroll a reference image for a subject into the enrollment gallery.

- Operation id  
  EnrollSubject

- Description  
  This endpoint accepts a base64 encoded reference image (see Info.SupportedImageFormats), a  
  SubjectId, and an ImageId. The algorithm MUST create a biometric reference from the image  
  and store it in the gallery, identified by the pair (SubjectId, ImageId).

  A subject can have multiple biometric references submitted as separate requests with the  
  same SubjectId and distinct ImageIds. If a biometric reference with the same (SubjectId,  
  ImageId) already exists, it MUST be replaced by one created from the newly provided image.

  If the reference image cannot be processed (e.g. failure to extract), the algorithm MUST  
  respond with a 400 and MUST NOT modify the enrollment gallery.

  The service holds a single enrollment gallery. It persists across calls to this endpoint and  
  is searched by subsequent calls to /v1/search. The gallery is emptied by a call to  
  DELETE /v1/gallery, or when the service is restarted.

- Tags  
  Biometric Operations

#### RequestBody

*Required*

A biometric reference image, with the SubjectId and ImageId under which it is to be
enrolled.

- application/json

```typescript
// A request to enroll a single image, from which the algorithm creates one biometric reference
// in the enrollment gallery. A subject may be enrolled with multiple biometric references by
// submitting separate requests with the same SubjectId and distinct ImageIds. The pair
// (SubjectId, ImageId) uniquely identifies a single enrolled biometric reference within the
// gallery. Enrolling a (SubjectId, ImageId) pair that already exists in the gallery MUST
// replace the existing biometric reference.
// 
{
  // A unique identifier for the subject being enrolled.
  SubjectId: string
  // An identifier for the biometric reference created from this image, unique among the
  // subject's references. The combination of SubjectId and ImageId uniquely identifies a
  // single biometric reference. Multiple references for the same subject are distinguished
  // by different ImageId values.
  // 
  ImageId: string
  // Data transfer object for an image.
  // 
  Image: {
    // The captured biometric image, encoded as a base64 string. The image format is not sent
    // separately; the algorithm MUST determine it from the image content. The format MUST be
    // one of the formats the algorithm lists in Info.SupportedImageFormats. PNG MUST always be
    // supported.
    // 
    ImageData: string //format: byte
  }
}
```

#### Responses

- 204 Successful enrollment. A biometric reference has been added to, or replaced in, the gallery. No response body is returned.

- 400 Bad Request

`application/json`

```typescript
// Relevant and concise diagnostic information in the event of a client side error (e.g.
// malformed requests, or invalid image encoding).
// 
string
```

- 500 Internal Server Error

`application/json`

```typescript
// Relevant and concise diagnostic information in the event of a server side error (e.g.
// invalid license, out of memory, or an unexpected internal failure).
// 
string
```

***

### [POST]/v1/search

- Summary  
  Search the gallery with a biometric probe and return a biometric candidate list.

- Operation id  
  Search

- Description  
  This endpoint accepts a base64 encoded probe image (see Info.SupportedImageFormats) and a  
  MaxCandidates value.

  The response is a list of Candidate objects sorted in descending order by Score (most  
  similar first). The list MUST contain at most MaxCandidates entries, and MAY contain fewer.

  Each enrolled subject appears at most once in the list. If a subject has multiple biometric  
  references, the Candidate's Score MUST represent the subject's similarity to the probe, and  
  the algorithm MAY use the highest score across that subject's references or fuse them. The  
  ImageId is REQUIRED either way: it MUST be an ImageId enrolled under that SubjectId and MUST  
  identify the reference most responsible for the Score (see Candidate.ImageId).

  If the gallery is empty, the response MUST be a 200 with an empty Candidates list. If the  
  probe image cannot be processed, the algorithm MUST respond with a 400.

- Tags  
  Biometric Operations

#### RequestBody

*Required*

A probe biometric image and search parameters for a search of the gallery.

- application/json

```typescript
// A request to search the enrollment gallery for the candidates whose similarity scores
// against the biometric probe are highest.
// 
{
  // Data transfer object for an image.
  // 
  Image: {
    // The captured biometric image, encoded as a base64 string. The image format is not sent
    // separately; the algorithm MUST determine it from the image content. The format MUST be
    // one of the formats the algorithm lists in Info.SupportedImageFormats. PNG MUST always be
    // supported.
    // 
    ImageData: string //format: byte
  }
  // The maximum number of candidates to return. The response list MUST contain at most this
  // many entries. If MaxCandidates is greater than or equal to the number of enrolled
  // subjects, the response MUST contain every enrolled subject. MUST be greater than or
  // equal to 1.
  // 
  MaxCandidates: integer //minimum: 1
}
```

#### Responses

- 200 Successful search.

`application/json`

```typescript
// The result of a search against the enrollment gallery. Candidates are ordered from most to
// least similar to the probe.
// 
{
  // An ordered list of candidates from the enrollment gallery, sorted in descending order by
  // Score. The list will contain at most MaxCandidates entries, and MAY contain fewer (for
  // example when fewer subjects are enrolled than MaxCandidates).
  // 
  // A single candidate returned from a search. Each candidate represents one enrolled subject,
  // carries the subject's similarity score, and identifies the biometric reference most
  // responsible for that score.
  // 
  Candidates: {
    // The unique identifier of the enrolled subject.
    SubjectId: string
    // The ImageId of the subject's biometric reference most responsible for Score. ImageId is
    // the identifier the MdTF Backend uses to tie a result back to a gallery object, so it is
    // REQUIRED and MUST be an ImageId that was enrolled under this SubjectId. If Score is the
    // similarity score of a single reference, ImageId MUST identify that reference. If the
    // algorithm combines several of the subject's references to produce Score (fusion), ImageId
    // MUST identify the reference that contributed most to it. How the algorithm arrives at the
    // score is up to the algorithm.
    // 
    ImageId: string
    // A similarity score produced by the algorithm for this candidate. Scores MUST be
    // higher-is-better: higher values indicate greater similarity to the probe. Algorithms
    // that natively produce distances or dissimilarities MUST convert them (e.g. by negating)
    // before returning them. Candidates MUST be returned in descending order of Score (highest
    // score first).
    // 
    Score: number //format: float
  }[]
}
```

- 400 Bad Request

`application/json`

```typescript
// Relevant and concise diagnostic information in the event of a client side error (e.g.
// malformed requests, or invalid image encoding).
// 
string
```

- 500 Internal Server Error

`application/json`

```typescript
// Relevant and concise diagnostic information in the event of a server side error (e.g.
// invalid license, out of memory, or an unexpected internal failure).
// 
string
```

***

### [GET]/v1/gallery

- Summary  
  Returns the contents of the current enrollment gallery.

- Operation id  
  GetGallery

- Description  
  This endpoint returns the subject and reference counts, a ContentDigest, and the list of  
  every (SubjectId, ImageId) currently enrolled. It MUST reflect all successful calls to  
  /v1/enroll and DELETE /v1/gallery, and MUST return zero counts, an empty list and the empty  
  digest for an empty gallery (including after a service restart).

  The caller uses it to determine whether the gallery loaded is the intended one, before a  
  search or when deciding whether to reload, and to confirm that a deletion took effect.

- Tags  
  Gallery Management

#### Responses

- 200 Successful gallery query.

`application/json`

```typescript
// A description of the current contents of the enrollment gallery. The service holds a single
// gallery, and this object lets the caller verify that the gallery loaded is the intended one:
// compare the counts, the list of enrolled references, or the ContentDigest against the
// expected gallery.
// 
{
  // The number of distinct subjects currently enrolled in the gallery.
  SubjectCount: integer //minimum: 0
  // The total number of biometric references currently enrolled in the gallery, across all
  // subjects. Always greater than or equal to SubjectCount.
  // 
  ImageCount: integer //minimum: 0
  // A SHA-256 digest of the gallery contents, as lowercase hex, for a quick check that two
  // galleries are identical. It is computed over the enrolled references sorted by SubjectId
  // and then ImageId (ordinal, byte-wise comparison of the UTF-8 strings), where each
  // reference contributes the UTF-8 bytes of SubjectId, a newline character (0x0A), ImageId,
  // and a newline character. An empty gallery has the digest of empty input.
  // 
  ContentDigest: string
  // Every biometric reference currently enrolled, sorted by SubjectId and then ImageId. The
  // list is empty for an empty gallery.
  // 
  // One enrolled biometric reference.
  Images: {
    // The identifier of the subject the reference is enrolled under.
    SubjectId: string
    // The identifier of the biometric reference, unique among the subject's references.
    ImageId: string
  }[]
}
```

- 500 Internal Server Error

`application/json`

```typescript
// Relevant and concise diagnostic information in the event of a server side error (e.g.
// invalid license, out of memory, or an unexpected internal failure).
// 
string
```

***

### [DELETE]/v1/gallery

- Summary  
  Delete every enrolled biometric reference from the gallery.

- Operation id  
  DeleteGallery

- Description  
  This endpoint removes all subjects and biometric references from the enrollment gallery. It  
  MUST be idempotent: deleting an empty gallery succeeds with a 204. After a successful call,  
  /v1/search MUST return an empty Candidates list until new enrollments are made.

- Tags  
  Gallery Management

#### Responses

- 204 Successful deletion. The gallery is empty. No response body is returned.

- 500 Internal Server Error

`application/json`

```typescript
// Relevant and concise diagnostic information in the event of a server side error (e.g.
// invalid license, out of memory, or an unexpected internal failure).
// 
string
```

***

### [GET]/v1/info

- Summary  
  Returns basic information for the algorithm.

- Operation id  
  GetInfo

- Description  
  This endpoint returns some basic information about the algorithm.

- Tags  
  Algorithm Information

#### Responses

- 200 info response object

`application/json`

```typescript
// Basic information describing the algorithm.
{
  // Name of algorithm.
  AlgorithmName: string
  // Algorithm version identifier.
  AlgorithmVersion: string
  // A string enum describing the type of biometric images the algorithm is meant to process.
  // An algorithm declares exactly one modality, and its gallery holds images of that
  // modality only. Cross-modality comparison and multi-modal fusion are out of scope. To
  // test several modalities, submit a separate algorithm for each. Images of any other
  // modality SHOULD be rejected with a 400.
  // 
  AlgorithmModality: enum[Face, Finger, Iris, Palm]
  // The image formats the algorithm accepts in Image.ImageData. MUST include PNG.
  // 
  SupportedImageFormats: enum[PNG, JPEG, JPEG2000, BMP, TIFF, WSQ][] //minItems: 1 //uniqueItems: true
  // Name of the Company which produced the algorithm.
  CompanyName: string
  // The email address of an engineer or other technical resource to contact in the event of
  // an error running your service.
  // 
  TechnicalContactEmail: string
  // The recommended allocation of CPUs for the deployed docker container.
  RecommendedCPUs: number //format: float //maximum: 8
  // The recommended allocation of memory (MB) for the deployed docker container.
  RecommendedMem: integer //maximum: 8192
  // A string enum describing which collection event the algorithm is being submitted for.
  Test: enum[MDTF_2025_IDENTIFICATION]
  // Vendor-defined threshold values for positive identification. Scores are higher-is-better,
  // and the vendor chooses the threshold values. FPIR depends on the number of enrolled
  // subjects in the gallery, so each threshold is given for a stated GallerySize. A
  // Candidate Score greater than or equal to the Threshold (Score >= Threshold) indicates a
  // positive identification decision at that FPIR for a gallery of that size.
  // 
  // The GallerySize values that MUST be provided will be specified for each evaluation. For
  // each GallerySize provided, a threshold MUST be given for every FPIR value, and each
  // (GallerySize, FPIR) pair MUST appear only once.
  // 
  // Selecting a threshold: for a gallery of N subjects, the entries with the smallest listed
  // GallerySize that is greater than or equal to N are used. If N is larger than every listed
  // GallerySize, no threshold applies; the gallery is out of range for this algorithm, and
  // the MdTF Backend MUST treat this as an error (gallery preparation fails) rather than
  // using a smaller gallery's thresholds.
  // 
  // A vendor-defined threshold for positive identification at one FPIR, for one gallery size.
  // 
  BiometricThresholds: {
    // The number of enrolled subjects in the gallery for which the threshold was calibrated.
    // FPIR is the chance that a probe with no mate in the gallery returns a false positive,
    // and that chance grows with the number of subjects searched, so the same FPIR needs a
    // higher threshold for a larger gallery.
    // 
    GallerySize: integer //minimum: 1
    // The False Positive Identification Rate this threshold targets.
    FPIR: enum[1:1e3, 1:1e4, 1:1e5, 1:1e6]
    // Threshold value, in the same units as Candidate.Score. Compared as
    // Score >= Threshold.
    // 
    Threshold: number //format: double
  }[] //minItems: 4
}
```

- 500 Internal Server Error

`application/json`

```typescript
// Relevant and concise diagnostic information in the event of a server side error (e.g.
// invalid license, out of memory, or an unexpected internal failure).
// 
string
```

## References

### #/components/schemas/Image

```typescript
// Data transfer object for an image.
// 
{
  // The captured biometric image, encoded as a base64 string. The image format is not sent
  // separately; the algorithm MUST determine it from the image content. The format MUST be
  // one of the formats the algorithm lists in Info.SupportedImageFormats. PNG MUST always be
  // supported.
  // 
  ImageData: string //format: byte
}
```

### #/components/schemas/EnrollmentRequest

```typescript
// A request to enroll a single image, from which the algorithm creates one biometric reference
// in the enrollment gallery. A subject may be enrolled with multiple biometric references by
// submitting separate requests with the same SubjectId and distinct ImageIds. The pair
// (SubjectId, ImageId) uniquely identifies a single enrolled biometric reference within the
// gallery. Enrolling a (SubjectId, ImageId) pair that already exists in the gallery MUST
// replace the existing biometric reference.
// 
{
  // A unique identifier for the subject being enrolled.
  SubjectId: string
  // An identifier for the biometric reference created from this image, unique among the
  // subject's references. The combination of SubjectId and ImageId uniquely identifies a
  // single biometric reference. Multiple references for the same subject are distinguished
  // by different ImageId values.
  // 
  ImageId: string
  // Data transfer object for an image.
  // 
  Image: {
    // The captured biometric image, encoded as a base64 string. The image format is not sent
    // separately; the algorithm MUST determine it from the image content. The format MUST be
    // one of the formats the algorithm lists in Info.SupportedImageFormats. PNG MUST always be
    // supported.
    // 
    ImageData: string //format: byte
  }
}
```

### #/components/schemas/Candidate

```typescript
// A single candidate returned from a search. Each candidate represents one enrolled subject,
// carries the subject's similarity score, and identifies the biometric reference most
// responsible for that score.
// 
{
  // The unique identifier of the enrolled subject.
  SubjectId: string
  // The ImageId of the subject's biometric reference most responsible for Score. ImageId is
  // the identifier the MdTF Backend uses to tie a result back to a gallery object, so it is
  // REQUIRED and MUST be an ImageId that was enrolled under this SubjectId. If Score is the
  // similarity score of a single reference, ImageId MUST identify that reference. If the
  // algorithm combines several of the subject's references to produce Score (fusion), ImageId
  // MUST identify the reference that contributed most to it. How the algorithm arrives at the
  // score is up to the algorithm.
  // 
  ImageId: string
  // A similarity score produced by the algorithm for this candidate. Scores MUST be
  // higher-is-better: higher values indicate greater similarity to the probe. Algorithms
  // that natively produce distances or dissimilarities MUST convert them (e.g. by negating)
  // before returning them. Candidates MUST be returned in descending order of Score (highest
  // score first).
  // 
  Score: number //format: float
}
```

### #/components/schemas/SearchRequest

```typescript
// A request to search the enrollment gallery for the candidates whose similarity scores
// against the biometric probe are highest.
// 
{
  // Data transfer object for an image.
  // 
  Image: {
    // The captured biometric image, encoded as a base64 string. The image format is not sent
    // separately; the algorithm MUST determine it from the image content. The format MUST be
    // one of the formats the algorithm lists in Info.SupportedImageFormats. PNG MUST always be
    // supported.
    // 
    ImageData: string //format: byte
  }
  // The maximum number of candidates to return. The response list MUST contain at most this
  // many entries. If MaxCandidates is greater than or equal to the number of enrolled
  // subjects, the response MUST contain every enrolled subject. MUST be greater than or
  // equal to 1.
  // 
  MaxCandidates: integer //minimum: 1
}
```

### #/components/schemas/SearchResult

```typescript
// The result of a search against the enrollment gallery. Candidates are ordered from most to
// least similar to the probe.
// 
{
  // An ordered list of candidates from the enrollment gallery, sorted in descending order by
  // Score. The list will contain at most MaxCandidates entries, and MAY contain fewer (for
  // example when fewer subjects are enrolled than MaxCandidates).
  // 
  // A single candidate returned from a search. Each candidate represents one enrolled subject,
  // carries the subject's similarity score, and identifies the biometric reference most
  // responsible for that score.
  // 
  Candidates: {
    // The unique identifier of the enrolled subject.
    SubjectId: string
    // The ImageId of the subject's biometric reference most responsible for Score. ImageId is
    // the identifier the MdTF Backend uses to tie a result back to a gallery object, so it is
    // REQUIRED and MUST be an ImageId that was enrolled under this SubjectId. If Score is the
    // similarity score of a single reference, ImageId MUST identify that reference. If the
    // algorithm combines several of the subject's references to produce Score (fusion), ImageId
    // MUST identify the reference that contributed most to it. How the algorithm arrives at the
    // score is up to the algorithm.
    // 
    ImageId: string
    // A similarity score produced by the algorithm for this candidate. Scores MUST be
    // higher-is-better: higher values indicate greater similarity to the probe. Algorithms
    // that natively produce distances or dissimilarities MUST convert them (e.g. by negating)
    // before returning them. Candidates MUST be returned in descending order of Score (highest
    // score first).
    // 
    Score: number //format: float
  }[]
}
```

### #/components/schemas/GalleryInfo

```typescript
// A description of the current contents of the enrollment gallery. The service holds a single
// gallery, and this object lets the caller verify that the gallery loaded is the intended one:
// compare the counts, the list of enrolled references, or the ContentDigest against the
// expected gallery.
// 
{
  // The number of distinct subjects currently enrolled in the gallery.
  SubjectCount: integer //minimum: 0
  // The total number of biometric references currently enrolled in the gallery, across all
  // subjects. Always greater than or equal to SubjectCount.
  // 
  ImageCount: integer //minimum: 0
  // A SHA-256 digest of the gallery contents, as lowercase hex, for a quick check that two
  // galleries are identical. It is computed over the enrolled references sorted by SubjectId
  // and then ImageId (ordinal, byte-wise comparison of the UTF-8 strings), where each
  // reference contributes the UTF-8 bytes of SubjectId, a newline character (0x0A), ImageId,
  // and a newline character. An empty gallery has the digest of empty input.
  // 
  ContentDigest: string
  // Every biometric reference currently enrolled, sorted by SubjectId and then ImageId. The
  // list is empty for an empty gallery.
  // 
  // One enrolled biometric reference.
  Images: {
    // The identifier of the subject the reference is enrolled under.
    SubjectId: string
    // The identifier of the biometric reference, unique among the subject's references.
    ImageId: string
  }[]
}
```

### #/components/schemas/GalleryEntry

```typescript
// One enrolled biometric reference.
{
  // The identifier of the subject the reference is enrolled under.
  SubjectId: string
  // The identifier of the biometric reference, unique among the subject's references.
  ImageId: string
}
```

### #/components/schemas/IdentificationThreshold

```typescript
// A vendor-defined threshold for positive identification at one FPIR, for one gallery size.
// 
{
  // The number of enrolled subjects in the gallery for which the threshold was calibrated.
  // FPIR is the chance that a probe with no mate in the gallery returns a false positive,
  // and that chance grows with the number of subjects searched, so the same FPIR needs a
  // higher threshold for a larger gallery.
  // 
  GallerySize: integer //minimum: 1
  // The False Positive Identification Rate this threshold targets.
  FPIR: enum[1:1e3, 1:1e4, 1:1e5, 1:1e6]
  // Threshold value, in the same units as Candidate.Score. Compared as
  // Score >= Threshold.
  // 
  Threshold: number //format: double
}
```

### #/components/schemas/Info

```typescript
// Basic information describing the algorithm.
{
  // Name of algorithm.
  AlgorithmName: string
  // Algorithm version identifier.
  AlgorithmVersion: string
  // A string enum describing the type of biometric images the algorithm is meant to process.
  // An algorithm declares exactly one modality, and its gallery holds images of that
  // modality only. Cross-modality comparison and multi-modal fusion are out of scope. To
  // test several modalities, submit a separate algorithm for each. Images of any other
  // modality SHOULD be rejected with a 400.
  // 
  AlgorithmModality: enum[Face, Finger, Iris, Palm]
  // The image formats the algorithm accepts in Image.ImageData. MUST include PNG.
  // 
  SupportedImageFormats: enum[PNG, JPEG, JPEG2000, BMP, TIFF, WSQ][] //minItems: 1 //uniqueItems: true
  // Name of the Company which produced the algorithm.
  CompanyName: string
  // The email address of an engineer or other technical resource to contact in the event of
  // an error running your service.
  // 
  TechnicalContactEmail: string
  // The recommended allocation of CPUs for the deployed docker container.
  RecommendedCPUs: number //format: float //maximum: 8
  // The recommended allocation of memory (MB) for the deployed docker container.
  RecommendedMem: integer //maximum: 8192
  // A string enum describing which collection event the algorithm is being submitted for.
  Test: enum[MDTF_2025_IDENTIFICATION]
  // Vendor-defined threshold values for positive identification. Scores are higher-is-better,
  // and the vendor chooses the threshold values. FPIR depends on the number of enrolled
  // subjects in the gallery, so each threshold is given for a stated GallerySize. A
  // Candidate Score greater than or equal to the Threshold (Score >= Threshold) indicates a
  // positive identification decision at that FPIR for a gallery of that size.
  // 
  // The GallerySize values that MUST be provided will be specified for each evaluation. For
  // each GallerySize provided, a threshold MUST be given for every FPIR value, and each
  // (GallerySize, FPIR) pair MUST appear only once.
  // 
  // Selecting a threshold: for a gallery of N subjects, the entries with the smallest listed
  // GallerySize that is greater than or equal to N are used. If N is larger than every listed
  // GallerySize, no threshold applies; the gallery is out of range for this algorithm, and
  // the MdTF Backend MUST treat this as an error (gallery preparation fails) rather than
  // using a smaller gallery's thresholds.
  // 
  // A vendor-defined threshold for positive identification at one FPIR, for one gallery size.
  // 
  BiometricThresholds: {
    // The number of enrolled subjects in the gallery for which the threshold was calibrated.
    // FPIR is the chance that a probe with no mate in the gallery returns a false positive,
    // and that chance grows with the number of subjects searched, so the same FPIR needs a
    // higher threshold for a larger gallery.
    // 
    GallerySize: integer //minimum: 1
    // The False Positive Identification Rate this threshold targets.
    FPIR: enum[1:1e3, 1:1e4, 1:1e5, 1:1e6]
    // Threshold value, in the same units as Candidate.Score. Compared as
    // Score >= Threshold.
    // 
    Threshold: number //format: double
  }[] //minItems: 4
}
```

### #/components/schemas/RequestError

```typescript
// Relevant and concise diagnostic information in the event of a client side error (e.g.
// malformed requests, or invalid image encoding).
// 
string
```

### #/components/schemas/ServerError

```typescript
// Relevant and concise diagnostic information in the event of a server side error (e.g.
// invalid license, out of memory, or an unexpected internal failure).
// 
string
```

### #/components/requestBodies/enrollment_request

- application/json

```typescript
// A request to enroll a single image, from which the algorithm creates one biometric reference
// in the enrollment gallery. A subject may be enrolled with multiple biometric references by
// submitting separate requests with the same SubjectId and distinct ImageIds. The pair
// (SubjectId, ImageId) uniquely identifies a single enrolled biometric reference within the
// gallery. Enrolling a (SubjectId, ImageId) pair that already exists in the gallery MUST
// replace the existing biometric reference.
// 
{
  // A unique identifier for the subject being enrolled.
  SubjectId: string
  // An identifier for the biometric reference created from this image, unique among the
  // subject's references. The combination of SubjectId and ImageId uniquely identifies a
  // single biometric reference. Multiple references for the same subject are distinguished
  // by different ImageId values.
  // 
  ImageId: string
  // Data transfer object for an image.
  // 
  Image: {
    // The captured biometric image, encoded as a base64 string. The image format is not sent
    // separately; the algorithm MUST determine it from the image content. The format MUST be
    // one of the formats the algorithm lists in Info.SupportedImageFormats. PNG MUST always be
    // supported.
    // 
    ImageData: string //format: byte
  }
}
```

### #/components/requestBodies/search_request

- application/json

```typescript
// A request to search the enrollment gallery for the candidates whose similarity scores
// against the biometric probe are highest.
// 
{
  // Data transfer object for an image.
  // 
  Image: {
    // The captured biometric image, encoded as a base64 string. The image format is not sent
    // separately; the algorithm MUST determine it from the image content. The format MUST be
    // one of the formats the algorithm lists in Info.SupportedImageFormats. PNG MUST always be
    // supported.
    // 
    ImageData: string //format: byte
  }
  // The maximum number of candidates to return. The response list MUST contain at most this
  // many entries. If MaxCandidates is greater than or equal to the number of enrolled
  // subjects, the response MUST contain every enrolled subject. MUST be greater than or
  // equal to 1.
  // 
  MaxCandidates: integer //minimum: 1
}
```

### #/components/responses/infoResponse

- application/json

```typescript
// Basic information describing the algorithm.
{
  // Name of algorithm.
  AlgorithmName: string
  // Algorithm version identifier.
  AlgorithmVersion: string
  // A string enum describing the type of biometric images the algorithm is meant to process.
  // An algorithm declares exactly one modality, and its gallery holds images of that
  // modality only. Cross-modality comparison and multi-modal fusion are out of scope. To
  // test several modalities, submit a separate algorithm for each. Images of any other
  // modality SHOULD be rejected with a 400.
  // 
  AlgorithmModality: enum[Face, Finger, Iris, Palm]
  // The image formats the algorithm accepts in Image.ImageData. MUST include PNG.
  // 
  SupportedImageFormats: enum[PNG, JPEG, JPEG2000, BMP, TIFF, WSQ][] //minItems: 1 //uniqueItems: true
  // Name of the Company which produced the algorithm.
  CompanyName: string
  // The email address of an engineer or other technical resource to contact in the event of
  // an error running your service.
  // 
  TechnicalContactEmail: string
  // The recommended allocation of CPUs for the deployed docker container.
  RecommendedCPUs: number //format: float //maximum: 8
  // The recommended allocation of memory (MB) for the deployed docker container.
  RecommendedMem: integer //maximum: 8192
  // A string enum describing which collection event the algorithm is being submitted for.
  Test: enum[MDTF_2025_IDENTIFICATION]
  // Vendor-defined threshold values for positive identification. Scores are higher-is-better,
  // and the vendor chooses the threshold values. FPIR depends on the number of enrolled
  // subjects in the gallery, so each threshold is given for a stated GallerySize. A
  // Candidate Score greater than or equal to the Threshold (Score >= Threshold) indicates a
  // positive identification decision at that FPIR for a gallery of that size.
  // 
  // The GallerySize values that MUST be provided will be specified for each evaluation. For
  // each GallerySize provided, a threshold MUST be given for every FPIR value, and each
  // (GallerySize, FPIR) pair MUST appear only once.
  // 
  // Selecting a threshold: for a gallery of N subjects, the entries with the smallest listed
  // GallerySize that is greater than or equal to N are used. If N is larger than every listed
  // GallerySize, no threshold applies; the gallery is out of range for this algorithm, and
  // the MdTF Backend MUST treat this as an error (gallery preparation fails) rather than
  // using a smaller gallery's thresholds.
  // 
  // A vendor-defined threshold for positive identification at one FPIR, for one gallery size.
  // 
  BiometricThresholds: {
    // The number of enrolled subjects in the gallery for which the threshold was calibrated.
    // FPIR is the chance that a probe with no mate in the gallery returns a false positive,
    // and that chance grows with the number of subjects searched, so the same FPIR needs a
    // higher threshold for a larger gallery.
    // 
    GallerySize: integer //minimum: 1
    // The False Positive Identification Rate this threshold targets.
    FPIR: enum[1:1e3, 1:1e4, 1:1e5, 1:1e6]
    // Threshold value, in the same units as Candidate.Score. Compared as
    // Score >= Threshold.
    // 
    Threshold: number //format: double
  }[] //minItems: 4
}
```

### #/components/responses/enrollResponse

Successful enrollment. A biometric reference has been added to, or replaced in, the gallery. No response body is returned.

### #/components/responses/searchResponse

- application/json

```typescript
// The result of a search against the enrollment gallery. Candidates are ordered from most to
// least similar to the probe.
// 
{
  // An ordered list of candidates from the enrollment gallery, sorted in descending order by
  // Score. The list will contain at most MaxCandidates entries, and MAY contain fewer (for
  // example when fewer subjects are enrolled than MaxCandidates).
  // 
  // A single candidate returned from a search. Each candidate represents one enrolled subject,
  // carries the subject's similarity score, and identifies the biometric reference most
  // responsible for that score.
  // 
  Candidates: {
    // The unique identifier of the enrolled subject.
    SubjectId: string
    // The ImageId of the subject's biometric reference most responsible for Score. ImageId is
    // the identifier the MdTF Backend uses to tie a result back to a gallery object, so it is
    // REQUIRED and MUST be an ImageId that was enrolled under this SubjectId. If Score is the
    // similarity score of a single reference, ImageId MUST identify that reference. If the
    // algorithm combines several of the subject's references to produce Score (fusion), ImageId
    // MUST identify the reference that contributed most to it. How the algorithm arrives at the
    // score is up to the algorithm.
    // 
    ImageId: string
    // A similarity score produced by the algorithm for this candidate. Scores MUST be
    // higher-is-better: higher values indicate greater similarity to the probe. Algorithms
    // that natively produce distances or dissimilarities MUST convert them (e.g. by negating)
    // before returning them. Candidates MUST be returned in descending order of Score (highest
    // score first).
    // 
    Score: number //format: float
  }[]
}
```

### #/components/responses/galleryInfoResponse

- application/json

```typescript
// A description of the current contents of the enrollment gallery. The service holds a single
// gallery, and this object lets the caller verify that the gallery loaded is the intended one:
// compare the counts, the list of enrolled references, or the ContentDigest against the
// expected gallery.
// 
{
  // The number of distinct subjects currently enrolled in the gallery.
  SubjectCount: integer //minimum: 0
  // The total number of biometric references currently enrolled in the gallery, across all
  // subjects. Always greater than or equal to SubjectCount.
  // 
  ImageCount: integer //minimum: 0
  // A SHA-256 digest of the gallery contents, as lowercase hex, for a quick check that two
  // galleries are identical. It is computed over the enrolled references sorted by SubjectId
  // and then ImageId (ordinal, byte-wise comparison of the UTF-8 strings), where each
  // reference contributes the UTF-8 bytes of SubjectId, a newline character (0x0A), ImageId,
  // and a newline character. An empty gallery has the digest of empty input.
  // 
  ContentDigest: string
  // Every biometric reference currently enrolled, sorted by SubjectId and then ImageId. The
  // list is empty for an empty gallery.
  // 
  // One enrolled biometric reference.
  Images: {
    // The identifier of the subject the reference is enrolled under.
    SubjectId: string
    // The identifier of the biometric reference, unique among the subject's references.
    ImageId: string
  }[]
}
```

### #/components/responses/galleryDeleteResponse

Successful deletion. The gallery is empty. No response body is returned.

### #/components/responses/BadRequest

- application/json

```typescript
// Relevant and concise diagnostic information in the event of a client side error (e.g.
// malformed requests, or invalid image encoding).
// 
string
```

### #/components/responses/InternalServerError

- application/json

```typescript
// Relevant and concise diagnostic information in the event of a server side error (e.g.
// invalid license, out of memory, or an unexpected internal failure).
// 
string
```