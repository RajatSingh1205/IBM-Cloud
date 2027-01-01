# Using the IBM Cloud CLI with IBM Container Registry

This document covers logging in to IBM Cloud from the command line, checking the Container Registry namespace and working with the image stored there.

## Details

| Item | Value |
|---|---|
| Region | `au-syd` (Sydney) |
| Registry | `au.icr.io` |
| Namespace | `rajat` |
| Image | `au.icr.io/rajat/cloudprac:latest` |

## Prerequisites

- An IBM Cloud account
- Docker Desktop, installed and running

## Initial setup

Install the IBM Cloud CLI from PowerShell run as administrator, then reopen PowerShell:

```powershell
iex (New-Object Net.WebClient).DownloadString('https://clis.cloud.ibm.com/install/powershell')
ibmcloud --version
```

Install the Container Registry plug-in:

```bash
ibmcloud plugin install container-registry
ibmcloud plugin list
```

## 1. Log in to IBM Cloud

```bash
ibmcloud login
```

Email and password login was rejected (`BXNIM0602E`, then `BXNIM0109E` for an empty password). Logging in with a one-time passcode worked:

```bash
ibmcloud login -a https://cloud.ibm.com -u passcode -p <ONE_TIME_PASSCODE>
```

![Failed password login followed by passcode login](Screenshot%202027-01-01%20192935.png)

After authentication, choose the region. Here it was `1` for `au-syd`.

![Successful login and region list](Screenshot%202027-01-01%20192952.png)

## 2. Set the region and create the namespace

```bash
ibmcloud target -r au-syd -g Default
ibmcloud cr region-set ap-south
```

`ap-south` is the registry region for `au.icr.io`. The namespace is created only once, so skip this command if it already exists:

```bash
ibmcloud cr namespace-add rajat
```

Check the namespace:

```bash
ibmcloud cr namespace-list
```

![Namespace list in the CLI](Screenshot%202027-01-01%20194131.png)

The same namespace in the IBM Cloud console:

![Namespaces page in the IBM Cloud console](Screenshot%202027-01-01%20194300.png)

## 3. Log Docker in to the registry

```bash
ibmcloud cr login
```

## 4. Build, tag and push the image

Run these from the `DOCPRAC` folder:

```bash
docker build -t cloudprac .
docker tag cloudprac au.icr.io/rajat/cloudprac:latest
docker push au.icr.io/rajat/cloudprac:latest
```

## 5. Verify the image

```bash
ibmcloud cr image-list
```

![Registry login and image list](Screenshot%202027-01-01%20194551.png)

The local `cloudprac` image and its registry tag share the same image ID:

![Images in Docker Desktop](Screenshot%202027-01-01%20194800.png)
