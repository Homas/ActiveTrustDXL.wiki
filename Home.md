# ActiveTrust Dossier/TIDE API DXL Service
The ActiveTrust DXL service exposes access to the ActiveTrust TIDE/Dossier API via the Data Exchange Layer (DXL) fabric.
## Installation
To start using the ActiveTrust Dossier/TIDE API DXL Service:

* Download the [Latest Release](https://github.com/Homas/ActiveTrustDXL/releases/latest)
* Extract the release .zip file
* View the `README.html` file located at the root of the extracted files.
  * The `README` links to the documentation which includes installation instructions and usage examples.

## Docker Support
A pre-built Docker image can be used as an alternative to installing a Python environment with the modules required for the ActiveTrust Dossier/TIDE API DXL service.

## Running
Once the application library has been installed and the configuration files are populated it can be started by executing the following command line:
```
python -m activetrustlookup <configuration-directory>
```
The <configuration-directory> argument must point to a directory containing the configuration files required for the application.
For example:
```
python -m activetrustlookup config
```
