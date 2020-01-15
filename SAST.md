# What is SAST?
[Source code analysis tools](https://www.owasp.org/index.php/Source_Code_Analysis_Tools), also referred to as Static Application Security Testing (SAST) tools, are designed to analyze source code and/or compiled versions of code to help find security flaws.

## Veracode Integration
Veracode provides a variety of [APIs](https://help.veracode.com/reader/LMv_dtSHyb7iIxAQznC~9w/HmF8Z4cz70Rb2y1p39tWDw) that allow you to programmatically interface with their offerings. Of those, this project currently integrates with two of the XML APIs to initiate scans of an application's build artifacts and to check the compliance of an application with the configured [application security policy](https://help.veracode.com/reader/Xsx4w5mUPDcfuttA34wSpw/mu4UfcGiSqSvfOB3006G0w) within Veracode.

If you'd like to submit an application build for scanning without affecting your application compliance (such as when a PR is opened), I suggest creating and specifying a sandbox at runtime.  See [Usage](https://github.com/SeisoLLC/easy_sast/blob/master/README.md#usage) for more information.