# Integration approach

**RGB client building blocks**

![RGB](https://github.com/bithyve/bitcointribe/assets/50690016/3aed93ef-8f31-4df9-aad6-e536290cad36)

* A native module bridge is used to establish bidirectional asynchronous communication with the native kotlin/swift lib
* The native module interacts with [rgb-lib-kotlin](https://github.com/RGB-Tools/rgb-lib-kotlin) on android and [rgb-lib-swift](https://github.com/RGB-Tools/rgb-lib-swift) on ios using helper artifact. 
* Both native libs are basically bindings of the [rgb-lib](https://github.com/RGB-Tools/rgb-lib) rust lib. 