# Introduction

[Zentral](https://github.com/zentralopensource/zentral) is a web server built on [Django](https://www.djangoproject.com/). Client devices must be enrolled to Zentral to manage configurations and receive events from OSQuery, Santa, or inventory from Munki managed clients. In addition to the client based technologies Zentral can connect also to other inventory systems like JAMF CasperSuite, Watchman Monitoring, FileWave, or Sal, and sync inventory data for clients via their respective APIs.
Events received from each inventory and client will be indexed, processed and stored with additional metadata in a fully searchable database.

Inventory is organized in BusinessUnits, depending on your use you may have just one or more BusinessUnits. It is recommended to create installation packages per BusinessUnit.

Zentral itself is has no agents, it is a centralized TLS server that provides API endpoints for supported technologies, such as [osquery](https://osquery.io), [Google Santa](https://github.com/google/santa), and [Munki](https://www.munki.org/munki/). Each technology must be seperately enrolled to Zentral via its own dedicated Zentral enrollment package. With a correctly configured `base.json` file, Zentral will generate an enrollment package for the available technologies via the setup section. Once the enrollment package from Zentral is installed, the technology will sync with Zentral.

**Info: Zentral setup as TLS endpoint for [osquery](https://osquery.io/)**

- Clients running [osqueryd](https://osquery.io/), enrolled to Zentral will pull osqueryd configurations and push back results to Zentral
- The base config for `osqueryd` on macOS / OS X based clients is stored in `/Library/LaunchDaemons/com.facebook.osqueryd.plist`
- The required certificate used by osquery is stored at `/usr/local/zentral/tls_server_certs.crt`


**Info: Zentral setup as TLS endpoint for [Google Santa](https://github.com/google/santa)** is a TLS endpoint for Google Santa

- Clients running [Santa](https://github.com/google/santa), enrolled with Zentral can pull Santa policies and push results back to Zentral.
- Path for Santa config on macOS clients is `/var/db/santa/config.plist`


**Info: Zentral setup to receive [Munki](https://www.munki.org/munki/) local inventory**

- Clients running [Munki](https://www.munki.org/munki/), enrolled with Zentral can pull Santa policies and push results back to Zentral.
- Path for munki postflight script on macOS clients is `/usr/local/munki/postflight.d/zentral` symlinked to /usr/local/zentral/munki/zentral_postflight`


**Addtional Helpful Info:**
- Packages downloaded to enroll a technology to Zentral are _**not signed**_ flat-packages for macOS / OS X. Zentral does not have a mechanism to deploy packages.
- If the `base.json` file is not configured correctly, there will be no error or warning upon installation of each enrollment package.
- The `tls_hostname` in `base.json` *must* correspond to the URL of your Zentral server or the client will not be able to communicate with the Zentral server.
- OSQuery may be enrolled via the CLI as described in the [OSQuery Remote Settings documentation](https://osquery.readthedocs.io/en/stable/deployment/remote/).
