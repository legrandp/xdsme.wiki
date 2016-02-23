
## Support for the Eiger Dectris HDF5 file format

For now, this support depends on the installation of the [ALBULA](https://www.dectris.com/Albula_Overview.html) software from Dectris.

Once installed, **XDSME** will need need to know the path of the python library contained in ALBULA. You will have to define this PATH with an environment variable named ALBULA_PYTHON_PATH. For example:

In bash:

```bash
export ALBULA_PYTHON_PATH="/software/albula/3.2/python"
```

In csh:

```csh
setenv ALBULA_PYTHON_PATH "/software/albula/3.2/python"
```
You can then check that this support works with using the following commands:

```bash
xio_info eiger_data/0.1dpf_8dps/0.1dpf_8dps_0.1trans_1_master.h5
xio_info -xds eiger_data/0.1dpf_8dps/0.1dpf_8dps_0.1trans_1_master.h5
xdsme eiger_data/0.1dpf_8dps/0.1dpf_8dps_0.1trans_1_master.h5
```
Notes:
- From the numerous .h5 files generated in a dataset, you need to point to the *_master.h5 file.
- xds will also need need the [H5ToXds](https://www.dectris.com/EIGER_X_Features.html) program from dectris.
- For more information see the [Eiger specific page on the xdswiki](http://strucbio.biologie.uni-konstanz.de/xdswiki/index.php/Eiger).