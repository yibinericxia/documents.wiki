## Memory

### Design Consideration
lazy

### Potential Memory Issues

1. Metaspace
Metaspace is the native memory for Java class metadata. In Java 8 and later it is not part of heap any more. The default of MaxMetaspaceSize depends on the environment, for some Kubernetes container, it is 100M, we can change it through JAVA_OPTIONS by 
```
-XX:MaxMetaspaceSize=512M 
```
or deployment yaml file
```
spec
  containers:
  - env:
    - name: JavA_OPTIONS
      value: '-Xms128m -Xmx1024m -XX:MaxmetaspaceSiize=512m'
```
so that the garbage collection can be triggered to deallocate class metadata and recycled to the OS. If metaspace is exausted, the **java.lang.OutOfMemoryError: Metaspace** will be issued. The detailed metaspace info can be viewed by the following command:

```
jstat -gcmetacapacity appPID
```
There are some other settings like MaxMetaspaceFreeRatio and MinMetaspaceFreeRatio