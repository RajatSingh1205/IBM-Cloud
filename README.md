# IBM Cloud Internship: Learning 

**Intern:** Rajat Kumar Singh
**Focus:** IBM Cloud (Watson AI services and Cloudant NoSQL database)

This repository documents what I have learned so far during my IBM Cloud internship. Each day covers the service I worked with, how I used it, and the commands or data involved.

---

## Table of Contents

- [Day 1: Watson Speech to Text and Text to Speech](#day-1-watson-speech-to-text-and-text-to-speech)
  - [1. Speech to Text](#1-speech-to-text)
  - [2. Text to Speech](#2-text-to-speech)
- [Day 2: IBM Cloudant](#day-2-ibm-cloudant)
  - [How to Create a Cloudant Instance](#how-to-create-a-cloudant-instance)
  - [How to Create a Database and Document](#how-to-create-a-database-and-document)
- [Day 3: Cloudant REST API with Postman](#day-3-cloudant-rest-api-with-postman)
  - [1. Get Token](#1-get-token)
  - [2. Get All Documents](#2-get-all-documents)
  - [3. Get a Document](#3-get-a-document)
  - [4. Post a Document](#4-post-a-document)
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

### How to Create a Cloudant Instance

1. **Log in** to the [IBM Cloud console](https://cloud.ibm.com).
2. Click **Catalog** in the top navigation bar.
3. In the search box, type **Cloudant** and select the **Cloudant** service from the results.
4. On the service creation page, configure the instance:
   - **Region:** Choose the location closest to you (I used Sydney, `au-syd`, to match my other services).
   - **Plan:** Select a plan. The free **Lite** plan, where available, is enough for learning and testing.
   - **Instance name:** Give it a meaningful name, for example `cloudant-internship`.
   - **Authentication method:** Choose **IAM** (recommended) or **IAM and legacy credentials**.
5. Review the summary and click **Create**.
6. Wait for the instance to be provisioned. It will then appear in your **Resource list** under *Databases*.
7. Open the instance and go to **Service credentials** to create credentials (API key and URL) if you want to connect to it from code or `curl`.
8. Click **Launch Dashboard** to open the Cloudant dashboard, where you manage databases and documents.

### How to Create a Database and Document

1. In the Cloudant dashboard, open the **Databases** tab.
2. Click **Create Database** (top right).
3. Enter a database name (lowercase letters, digits, and some symbols such as `_` and `-` are allowed, and it must start with a letter), choose **Non-partitioned**, and click **Create**.
4. Open the new database and click **Create Document** (or the **+** button next to *All Documents*).
5. Replace the default content with your JSON document, then click **Create Document** to save it.
6. The document now appears in the **All Documents** list, and Cloudant adds the `_id` and `_rev` fields automatically.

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

## Day 3: Cloudant REST API with Postman

On Day 3 I used **Postman** to work with my Cloudant database over its HTTP API. I grouped the requests in a collection named **IBM cloudant**.

| Request | Method | Purpose |
|---------|--------|---------|
| Get token | `POST` | Exchange an API key for an IAM access token |
| Get all documents | `GET` | List every document in the database |
| Get a document | `GET` | Fetch one document by its ID |
| post a doc | `POST` | Add a new document |

The database used is `rajat_singh_1205`. In the URLs below, `{host}` is the Cloudant host name, and `{username}` and `{password}` come from **Service credentials**.

### 1. Get Token

```
POST https://iam.cloud.ibm.com/identity/token
```

**Header:** `Content-Type: application/x-www-form-urlencoded`

**Body** (`x-www-form-urlencoded`):

| Key | Value |
|-----|-------|
| `grant_type` | `urn:ibm:params:oauth:grant-type:apikey` |
| `apikey` | `{apikey}` |

The response contains an `access_token`, which is temporary and is sent as `Authorization: Bearer {access_token}`.

### 2. Get All Documents

```
GET https://{username}:{password}@{host}/rajat_singh_1205/_all_docs?include_docs=true
```

`_all_docs` lists the documents, and `include_docs=true` returns their full contents instead of only the IDs and revisions.

### 3. Get a Document

```
GET https://{username}:{password}@{host}/rajat_singh_1205/rajat001
```

`rajat001` is the `_id` of the document being fetched.

### 4. Post a Document

```
POST https://{host}/rajat_singh_1205
```

**Headers:**

- `Authorization: Bearer {access_token}`
- `Content-Type: application/json`

**Example body:**

```json
{
  "name": "Sample User",
  "subject": "Cloud",
  "isActive": true
}
```

Cloudant generates an `_id` if none is supplied, and responds with the new document's `id` and `rev`.

---

## Key Takeaways

- IBM Cloud services are consumed through **REST APIs**, so they can be tested with `curl` or Postman.
- **Speech to Text** and **Text to Speech** are Watson AI services that convert between audio and text.
- Authentication uses service credentials, such as an **API key** plus a **service URL** specific to each instance and region.
- An IAM **access token** can be used in place of sending a username and password with each request.
- **Cloudant** stores flexible JSON documents, supporting nested objects and arrays without a fixed schema.

---

## Security Notes

- Replace placeholders such as `{apikey}`, `{url}`, `{host}`, and `{path_to_file}` with your own values. The placeholders above are intentionally left unfilled.
- **Never commit real API keys, passwords, or tokens to GitHub or share them publicly.** This includes credentials embedded in URLs. If one is exposed, delete that credential in the IBM Cloud dashboard and create a new one.
- Check exported Postman collections for credentials before committing them.

---

## Next Steps

*(This section will be updated as the internship continues.)*
