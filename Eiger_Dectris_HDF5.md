
## Support for the Eiger Dectris HDF5 file format

For this support depends on the installation of the [ALBULA](https://www.dectris.com/Albula_Overview.html) software from Dectris.

Once installed, **XDSME** will need need to know the path of the python library contained in Albula. You will have to define this PATH with an environment variable named: ALBULA_PYTHON_PATH. For exemple:

In bash:

```bash
export ALBULA_PYTHON_PATH="/software/albula/3.2/python"
```

In csh:

```csh
setenv ALBULA_PYTHON_PATH "/software/albula/3.2/python"
```
