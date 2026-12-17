# IBM Cloud Internship: Learning Journal

**Intern:** Rajat Kumar Singh
**Focus:** IBM Cloud (Watson AI services and Cloudant NoSQL database)

This repository documents what I have learned so far during my IBM Cloud internship. Each day covers the service I worked with, how I used it, and the commands or data involved.

---

## Table of Contents

- [Day 1: Watson Speech to Text and Text to Speech](#day-1-watson-speech-to-text-and-text-to-speech)
  - [1. Speech to Text](#1-speech-to-text)
  - [2. Text to Speech](#2-text-to-speech)
- [Day 2: IBM Cloudant](#day-2-ibm-cloudant)
- [Key Takeaways](#key-takeaways)
- [Security Notes](#security-notes)

---

## Day 1: Watson Speech to Text and Text to Speech

On Day 1 I provisioned two IBM Watson services on IBM Cloud (region: **Sydney, `au-syd`**) and called their REST APIs using `curl`.

Both services are authenticated with an **API key** and a service **URL**, which are available on the service's *Getting Started* page in the IBM Cloud dashboard.

### 1. Speech to Text

Converts spoken audio into written text.

**What I did:** Sent a FLAC audio file to the `/v1/recognize` endpoint and received a JSON transcript in response.

```bash
curl -X POST -u "apikey:{apikey}" \
--header "Content-Type: audio/flac" \
--data-binary @{path_to_file}audio-file.flac \
"{url}/v1/recognize"
```

| Part | Meaning |
|------|---------|
| `-X POST` | Sends an HTTP POST request |
| `-u "apikey:{apikey}"` | Basic authentication using the literal username `apikey` and my service API key as the password |
| `--header "Content-Type: audio/flac"` | Tells the service what audio format is being sent |
| `--data-binary @{path_to_file}audio-file.flac` | Uploads the audio file as raw binary data |
| `{url}/v1/recognize` | The Speech to Text recognition endpoint |

**Output:** A JSON response containing the transcript and a confidence score for each recognized segment.

### 2. Text to Speech

Converts written text into natural-sounding audio.

**What I did:** Sent a text string to the `/v1/synthesize` endpoint and saved the generated audio as a WAV file.

```bash
curl -X POST -u "apikey:{apikey}" \
--header "Content-Type: application/json" \
--header "Accept: audio/wav" \
--data "{\"text\":\"hello world\"}" \
--output hello_world.wav \
"{url}/v1/synthesize?voice=en-US_MichaelV3Voice"
```

| Part | Meaning |
|------|---------|
| `Content-Type: application/json` | The request body is JSON |
| `Accept: audio/wav` | Requests the response as a WAV audio file |
| `--data "{\"text\":\"hello world\"}"` | The text to be spoken |
| `--output hello_world.wav` | Saves the audio response to a local file |
| `?voice=en-US_MichaelV3Voice` | Selects the US English male voice "Michael" (V3) |

**Output:** A file named `hello_world.wav` that speaks "hello world".

---

## Day 2: IBM Cloudant

IBM Cloudant is a fully managed **NoSQL document database** on IBM Cloud. It stores data as **JSON documents** and is accessible over an HTTP API, which makes it a good fit for web and mobile applications.

**What I did:** Created a Cloudant instance, created a database, and added a JSON document containing my own profile information.

### Document created

```json
{
  "id": "rajat_singh",
  "name": "Rajat Kumar Singh",
  "email": "rajat.k.singh1209@gmail.com",
  "subject": "Cloud",
  "isActive": true,
  "skills": [
    "Java",
    "Spring Boot",
    "React"
  ],
  "address": {
    "city": "Aligarh",
    "country": "India"
  }
}
```

### Concepts shown in this document

| Concept | Example in the document |
|---------|-------------------------|
| String values | `"name"`, `"email"`, `"subject"` |
| Boolean value | `"isActive": true` |
| Array | `"skills": ["Java", "Spring Boot", "React"]` |
| Nested object | `"address": { "city": ..., "country": ... }` |

Unlike a relational (SQL) database, Cloudant does not require a fixed schema. Each document can have its own structure, and nested data such as `address` and `skills` can be stored directly inside one document rather than in separate tables.

> **Note:** Cloudant automatically adds `_id` and `_rev` fields to documents. `_id` uniquely identifies a document, and `_rev` tracks its revision history.

---

## Key Takeaways

- IBM Cloud services are consumed through **REST APIs**, so they can be tested with simple `curl` commands.
- **Speech to Text** and **Text to Speech** are Watson AI services that convert between audio and text.
- Authentication uses an **API key** plus a **service URL** specific to each service instance and region.
- **Cloudant** stores flexible JSON documents, supporting nested objects and arrays without a fixed schema.

---

## Security Notes

- Replace `{apikey}`, `{url}`, and `{path_to_file}` with your own values when running the commands. The placeholders above are intentionally left unfilled.
- **Never commit real API keys to GitHub or share them publicly.** If a key is ever exposed, regenerate it from the IBM Cloud dashboard.

---

## Next Steps

*(This section will be updated as the internship continues.)*
