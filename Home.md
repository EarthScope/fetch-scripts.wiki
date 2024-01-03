## Quick start

1. Download the latest version of desired scripts from the [repository](https://github.com/EarthScope/fetch-scripts/).  Direct links:
  * [FetchData](https://github.com/EarthScope/fetch-scripts/raw/main/FetchData)
  * [FetchMetadata](https://github.com/EarthScope/fetch-scripts/raw/main/FetchMetaData)
  * [FetchEvent](https://github.com/EarthScope/fetch-scripts/raw/main/FetchEvent)
  * [FetchSyn](https://github.com/EarthScope/fetch-scripts/raw/main/FetchSyn)
1. Make the scripts executable (e.g 'chmod +x FetchData') if needed
1. Run script to print usage message

## Tutorial with examples

See [Running the scripts](Running-the-scripts)

## Using the scripts with data centers other than EarthScope

See [Using other data centers](Using-other-data-centers)

## Perl requirements

The Perl scripts should run with any relatively recent Perl interpreter.  In some cases, particularly for older Perl releases, you might need to install some required modules, namely **XML::SAX** and **Bundle::LWP** (libwww-perl).  The procedure to install these modules is system dependent, for most Unix/Linux OSes they can be installed using the package management system.  In addition to Perl only network access to the EarthScope web services is needed.

For large data requests installing the **XML::SAX::ExpatXS** Perl module will significantly increase the parsing speed of XML metadata used by all scripts.

## Running the Perl scripts on Windows

Most Windows computers do not have Perl by default and one must be installed.  Any distribution of Perl should work as long as the required modules are included.  The [Strawberry Perl](http://strawberryperl.com/) distribution for Windows is known to work and is recommended.

Once installed, the Fetch scripts may be run from a command prompt (e.g. Windows PowerShell) by typing **perl** followed by the name of the script.  For example:

```Console
PS C:\Users\username\Downloads> perl .\FetchData
```

**Note**: the Fetch scripts are command-line oriented with no GUI, double-clicking them in Explorer using does not do anything useful.
