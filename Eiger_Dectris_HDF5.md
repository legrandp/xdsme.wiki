
## Support for the Dectris Eiger HDF5 file format

From release [v0.6.2 XDSME](https://github.com/legrandp/xdsme/releases) now support the reading of HDF5 master file by using the [pyfive module](https://github.com/jjhelmus/pyfive). This removes the previous dependency on [ALBULA](https://www.dectris.com/Albula_Overview.html) software from Dectris.

In order to efficiently process HDF5 files, you can install the XDS Neggia plugin from Dectris. Binaries of this plugin can be directly downloaded from the [Dectris website](https://www.dectris.com/neggia.html) after registration. You can also download the sources from the [Neggia github repository](https://github.com/dectris/neggia) and compile it yourself.
Or, you can download libraries compiled for Linux and OSX by [Martin Savko](https://github.com/MartinSavko) from here:

- [neggia_plugin_linux](http://bit.ly/neggia_plugin_linux)
- [neggia_plugin_osx](http://bit.ly/neggia_plugin_osx)

Once installed, **XDSME** will need need to know the path of the plugin installation to define the [XDS LIB](http://xds.mpimf-heidelberg.mpg.de/html_doc/xds_parameters.html#LIB=) keyword. This path can be defined with an environment variable named XDS_LIB_HDF5DEC. For example:

In bash:

```bash
export XDS_LIB_HDF5DEC="/home/users/progs/XDS/LIB/dectris-neggia.so"
```

In csh:

```csh
setenv  XDS_LIB_HDF5DEC "/home/users/progs/XDS/LIB/dectris-neggia.so"
```
You can then check that this support works with using the following commands:

```bash
xio_info -xds eiger_data/0.1dpf_8dps/0.1dpf_8dps_0.1trans_1_master.h5
xdsme eiger_data/0.1dpf_8dps/0.1dpf_8dps_0.1trans_1_master.h5
```
Notes:
- From the numerous .h5 files generated in a dataset, you need to point to the *_master.h5 file.
- If you don't have the Neggia plugin, xds will need need the [H5ToXds](https://www.dectris.com/EIGER_X_Features.html) program from dectris.
- For more information see the [Eiger specific page on the xdswiki](http://strucbio.biologie.uni-konstanz.de/xdswiki/index.php/Eiger).